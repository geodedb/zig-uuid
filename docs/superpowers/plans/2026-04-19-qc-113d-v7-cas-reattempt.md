# QC-113d V7 CAS State-Machine Extraction — Conditional Re-Attempt Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Status:** DEFERRED — do not execute until the Go/No-Go gate below passes.
> Original deferral rationale: commit `cb0f44d` body (V7 CAS state-machine extraction risks ABA-avoidance + PERF-40 cache-layout regressions).

**Goal:** Extract the V7 lock-free CAS state machine out of `Generator.newV7Atomic` (src/generator.zig:725-840) into a self-contained `V7Cas` abstraction — **without regressing** the ABA-avoidance guarantee of the single-word `cmpxchgStrong`, the PERF-40 fallback-counter cache-line isolation, the PERF-34 V7↔V1V6 cluster isolation, the SEC-P4-10/A1 retry budget (4096), or same-ms entropy-draw caching.

**Architecture:** `newV7Atomic` today mixes four concerns in one function: (1) retry-budget accounting + fallback counter bumps, (2) clock read, (3) packed-state transition decision (same-ms bump vs clock-advance vs saturation-sleep), (4) CAS publish + UUID emission. Tasks (1), (2), (4) are Generator-bound (they touch `self.stats.*` / `self.clockCall()` / `self.randCall()`). Task (3) is pure — a function from `(old_state_u64, clock_ms_u, cached_rand_seq_u12) → Transition`. The refactor wraps (3) in a `V7Cas` namespace of pure helpers. The retry loop stays in `newV7Atomic` (so the fence pattern, counter bumps, and emission are unchanged) — only the decision tree moves. This is the minimum-disturbance shape that keeps every witness test green.

**Tech Stack:** Zig 0.16.0, `std.atomic.Value(u64)`, `std.Io`, existing test harness in `src/generator_test.zig`, `zig build test` + `zig build check` + `zig build bench` + `zig build bench-contention`.

---

## Go / No-Go Gate

**Do not execute any task below until BOTH of the following are true.** The original deferral is still authoritative until these conditions are met — spending engineering time on this refactor without them is a net-negative against the invariants the current shape protects.

- [ ] **Trigger A — named perf win OR named readability win:**
  - (A1) A separate perf finding has been filed that *requires* a cleaner V7 CAS shape to land (e.g. a future PERF-4X that introduces a second cmpxchg path, splits the state word, or adds a fairness / backoff strategy that would be unsafe to weave through the current monolith), OR
  - (A2) A QC finding ≥ Medium has been filed post-2026-04-19 against `newV7Atomic` specifically (not QC-113 which is closed) where the reviewer cites a concrete maintainability incident (bug caused by the monolith, not "it's long"). Citation: filed QC-id + finding body.

- [ ] **Trigger B — invariants still hold in current tree:**
  - `zig build test` green on linux-gnu + x86_64-windows-gnu + aarch64-macos
  - `test "PERF-40: stats on isolated cache line"` passes (src/generator_test.zig:1405)
  - `test "PERF-34: V7 and V1V6 clusters occupy distinct cache lines"` passes (src/generator_test.zig:1310)
  - `v7_atomic_state` is still a single `std.atomic.Value(u64)` whose low 12 bits are `seq` and whose upper 52 bits are `ms` (src/generator.zig:189, helpers :695-705). If the state word has already widened / split, this plan is obsolete — archive it and start a new plan.

If either Trigger fires without the other, **stop and update this file's header** with what changed; do not start execution.

---

## File Structure

- Modify: `src/generator.zig:689-712` — the `V7Cas` helpers will live where `v7PackState` / `v7UnpackMs` / `v7UnpackSeq` / `bumpFallback` already live.
- Modify: `src/generator.zig:725-840` — `newV7Atomic` body rewires to call `V7Cas.transition` inside the existing retry loop.
- Modify: `src/generator_test.zig` — add 4 new unit tests for the extracted pure helpers (same-ms bump, clock-advance, saturation, ABA-safe re-read), keep all existing PERF-34 / PERF-40 tests intact.
- Modify: `docs/QUALITY_GAP_ANALYSIS.md` and `docs/GAP_ANALYSIS_RESOLVED.md` — move QC-113d from Deferred to Resolved, cite the new commit.
- Create: none. Do **not** create a new `src/v7_cas.zig` file — the Generator field layout tests (PERF-34 / PERF-40 witnesses) rely on `@offsetOf(Generator, "stats")` and splitting into a sibling module is not required by the refactor. Keeping everything in `generator.zig` minimizes the diff against the PERF-40 witness.

---

## Task 1: Pre-flight — capture baselines the refactor must preserve

**Files:**
- Modify: none (capture-only)
- Test: `src/generator_test.zig` (run existing tests to record baselines)

- [ ] **Step 1: Run the full test suite and record the pass count**

Run: `zig build test 2>&1 | tail -20`
Expected: `257 pass + 1 skip` (the Windows-only skip is `SIOCGIFCONF`).
Record the exact number; Task 7 will compare.

- [ ] **Step 2: Run integration tests**

Run: `zig build test-integration 2>&1 | tail -5`
Expected: `37/37` pass.

- [ ] **Step 3: Run the contention bench on the current tree and save the result JSON**

Run: `zig build bench-contention -Doptimize=ReleaseFast -- --out /tmp/qc-113d-baseline-contention.json`
Expected: writes `/tmp/qc-113d-baseline-contention.json`. Record `ns_per_op` and `lockfree_fallbacks` for the 8-thread lockfree row.

- [ ] **Step 4: Run the single-thread micro bench and save**

Run: `zig build bench -Doptimize=ReleaseFast -- --out /tmp/qc-113d-baseline-single.json`
Expected: writes `/tmp/qc-113d-baseline-single.json`. Record `ns_per_op` for `newV7` and `newV7AtomicThroughput`.

- [ ] **Step 5: No commit** — this is capture-only. The baseline files live in `/tmp` and are consumed by Task 7.

---

## Task 2: Add a compile-time witness pinning the state-word shape

Prevents a future refactor from silently widening `v7_atomic_state` past `u64`, which would invalidate every ABA argument the rest of the plan rests on.

**Files:**
- Test: `src/generator_test.zig` (append one test near the existing PERF tests)

- [ ] **Step 1: Write the failing test**

Append to `src/generator_test.zig`, just below the `PERF-40` test at line 1409:

```zig
// QC-113d: lock the V7 atomic-state word at exactly u64.  The
// V7Cas refactor (below) rests on the single-word ABA-avoidance
// argument — if a future change widens this field to u128 or
// splits it into two atomics, the cmpxchgStrong loop in
// newV7Atomic stops being ABA-safe and the V7Cas helpers
// extracted by QC-113d must be revisited before the build
// compiles again.
test "QC-113d: v7_atomic_state is a single u64 atomic" {
    const F = @FieldType(Generator, "v7_atomic_state");
    try std.testing.expectEqual(@as(usize, 8), @sizeOf(F));
    // Round-trip a packed value to catch any Value<T> T-swap.
    var v = std.atomic.Value(u64).init(0);
    v.store((@as(u64, 1) << 12) | 0xABC, .release);
    try std.testing.expectEqual(@as(u64, 1), v.load(.acquire) >> 12);
    try std.testing.expectEqual(@as(u12, 0xABC), @as(u12, @truncate(v.load(.acquire) & 0x0FFF)));
}
```

- [ ] **Step 2: Run test to verify it passes on the current tree**

Run: `zig build test 2>&1 | grep -E "QC-113d|passed|failed" | head -5`
Expected: PASS (the test is describing the state of the code as-is; it's a ratchet, not a new behavior).

- [ ] **Step 3: Commit**

```bash
git add src/generator_test.zig
git commit -m "test(quality): QC-113d prep — ratchet v7_atomic_state as single u64"
```

---

## Task 3: Introduce pure `V7Cas.transition` helper (no caller yet)

Extract the decision tree at src/generator.zig:783-819 into a pure function. Does not mutate Generator state; does not call `clockCall` or `randCall`. Returns what the caller should do.

**Files:**
- Modify: `src/generator.zig` — insert `V7Cas` after `bumpFallback` at line 712; append 4 new `test "..."` blocks at module scope (after the existing `test { _ = @import(...) }` aggregator at line 2369).
- Test: tests live in `src/generator.zig` itself — `V7Cas` and `v7UnpackMs/Seq` are intentionally non-`pub` (internal implementation detail; making them `pub` would leak the abstraction). The module-level `test "..."` blocks in generator.zig have direct visibility into private decls.

- [ ] **Step 1: Write the failing tests (all four)**

Append to the **end of `src/generator.zig`** (after the existing aggregator `test { _ = @import("generator_test.zig"); _ = @import("generator_state_test.zig"); }` at line 2369):

```zig
// QC-113d: V7Cas.transition pure-helper tests.  Live inside
// generator.zig (not generator_test.zig) so they can see the
// non-`pub` V7Cas namespace and v7UnpackMs/Seq helpers without
// leaking them into the public surface.

test "QC-113d V7Cas.transition: same-ms bump" {
    const old = (@as(u64, 100) << 12) | 5;
    const t = Generator.V7Cas.transition(old, 100, 0xABC);
    try std.testing.expectEqual(Generator.V7Cas.Kind.bump, t.kind);
    try std.testing.expectEqual(@as(u64, 100), Generator.v7UnpackMs(t.new_state));
    try std.testing.expectEqual(@as(u12, 6), Generator.v7UnpackSeq(t.new_state));
}

test "QC-113d V7Cas.transition: clock advance seeds from cached rand" {
    const old = (@as(u64, 100) << 12) | 5;
    const t = Generator.V7Cas.transition(old, 101, 0xABC);
    try std.testing.expectEqual(Generator.V7Cas.Kind.advance, t.kind);
    try std.testing.expectEqual(@as(u64, 101), Generator.v7UnpackMs(t.new_state));
    try std.testing.expectEqual(@as(u12, 0xABC), Generator.v7UnpackSeq(t.new_state));
}

test "QC-113d V7Cas.transition: saturation signals sleep" {
    const old = (@as(u64, 100) << 12) | 0xFFF;
    const t = Generator.V7Cas.transition(old, 100, 0);
    try std.testing.expectEqual(Generator.V7Cas.Kind.sleep, t.kind);
}

// QC-113d: V7Cas.transition — clock BEHIND old_ms (rollback within
// tolerance) still takes the same-ms path for monotonicity (SEC-R14-02).
test "QC-113d V7Cas.transition: clock behind preserves old_ms" {
    const old = (@as(u64, 100) << 12) | 5;
    const t = Generator.V7Cas.transition(old, 99, 0xABC);
    try std.testing.expectEqual(Generator.V7Cas.Kind.bump, t.kind);
    try std.testing.expectEqual(@as(u64, 100), Generator.v7UnpackMs(t.new_state));
    try std.testing.expectEqual(@as(u12, 6), Generator.v7UnpackSeq(t.new_state));
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `zig build test 2>&1 | grep -E "V7Cas|error:" | head -10`
Expected: FAIL — `error: use of undeclared identifier 'V7Cas'` (the namespace does not exist yet).

- [ ] **Step 3: Write the implementation**

Insert this block into `src/generator.zig` immediately after `bumpFallback` (after line 712, before the `/// PERF-21: lock-free V7 generation` doc block at line 714):

```zig
    /// QC-113d: pure state-transition helper for the V7 lock-free CAS
    /// path.  Keeps the decision tree (same-ms bump vs clock-advance
    /// seed vs saturation-sleep) separately testable WITHOUT touching
    /// Generator state: caller supplies the atomic-loaded old state,
    /// the current clock reading in ms, and the cached-rand seq to use
    /// if the clock-advance branch fires.  Caller owns the CAS publish
    /// and any counter bump / sleep.
    ///
    /// ABA-safety note: the transition is pure over `(old_state,
    /// clock_ms, rand_seq)` — it NEVER reads `v7_atomic_state` itself
    /// and NEVER splits the single-word compare into two loads.  The
    /// u64 round-trip ratchet (`test "QC-113d: v7_atomic_state is a
    /// single u64 atomic"`) guards the ABA argument.
    ///
    /// Layout note: V7Cas is a bare namespace (no fields) so it does
    /// not affect `@sizeOf(Generator)`.  The PERF-40 witness (stats on
    /// isolated cache line) and PERF-34 witness (V7/V1V6 clusters on
    /// distinct lines) depend on `@offsetOf(Generator, "stats")` being
    /// a multiple of 64 and on no field crossing a cluster boundary.
    /// Adding a zero-size namespace does not perturb either.
    const V7Cas = struct {
        const Kind = enum { bump, advance, sleep };

        const Transition = struct {
            kind: Kind,
            /// Packed `(ms:52 | seq:12)` to publish with cmpxchgStrong.
            /// Undefined when `kind == .sleep`.
            new_state: u64,
        };

        /// Pure state-transition decision.  Inputs:
        ///   - `old_state`   — result of `v7_atomic_state.load(.acquire)`
        ///   - `clock_ms_u`  — current wall-clock ms as u64
        ///   - `rand_seq`    — 12-bit entropy drawn by the caller and
        ///                     cached across retries (ignored unless
        ///                     `kind == .advance`)
        inline fn transition(old_state: u64, clock_ms_u: u64, rand_seq: u12) Transition {
            const old_ms = v7UnpackMs(old_state);
            const old_seq = v7UnpackSeq(old_state);

            if (clock_ms_u > old_ms) {
                return .{
                    .kind = .advance,
                    .new_state = v7PackState(clock_ms_u, rand_seq),
                };
            }
            if (old_seq == std.math.maxInt(u12)) {
                return .{ .kind = .sleep, .new_state = undefined };
            }
            return .{
                .kind = .bump,
                .new_state = v7PackState(old_ms, old_seq + 1),
            };
        }
    };
```

- [ ] **Step 4: Run tests to verify all four pass**

Run: `zig build test 2>&1 | grep -E "V7Cas|passed|fail" | head -10`
Expected: 4 new tests pass; the total test count is baseline + 5 (Task 2 added one, Task 3 adds four).

- [ ] **Step 5: Run PERF-40 and PERF-34 witnesses to verify layout is unchanged**

Run: `zig build test 2>&1 | grep -E "PERF-34|PERF-40"`
Expected: both tests pass (the zero-size namespace must not perturb `@offsetOf(Generator, "stats")`).

- [ ] **Step 6: Run `zig build check` across all targets**

Run: `make cross-compile-required 2>&1 | tail -10`
Expected: all five cross-compile targets pass.

- [ ] **Step 7: Commit**

```bash
git add src/generator.zig src/generator_test.zig
git commit -m "refactor(quality): QC-113d — extract pure V7Cas.transition helper (no caller yet)"
```

---

## Task 4: Rewire `newV7Atomic` to call `V7Cas.transition`

Replace lines 781-819 of src/generator.zig with a single call to the pure helper. Keep the retry loop, the clock read, the retry-budget accounting, and the entropy-draw cache in the caller — they are Generator-bound and must NOT move.

**Files:**
- Modify: `src/generator.zig:725-840` (body of `newV7Atomic`)

- [ ] **Step 1: Read the current body to confirm the exact shape**

Read `src/generator.zig:725-840` and confirm the three regions:
- Lines 725-763: function prelude (retry budget, cached-rand var)
- Lines 765-829: the `while` loop (target of this rewrite)
- Lines 831-840: emit + return (do not touch)

- [ ] **Step 2: Replace the decision tree in the loop body**

Replace the block from `const clock_ms = try clockToMs(self.clockCall());` (line 774) through `// CAS lost — retry with fresh state.` (line 828) with:

```zig
            const clock_ms = try clockToMs(self.clockCall());
            const clock_ms_u: u64 = @intCast(clock_ms);

            const old = self.v7_atomic_state.load(.acquire);

            // Draw cached entropy lazily — only if we might need it.
            // The transition helper is pure, so we pre-compute the
            // rand_seq it would consume in the advance branch.  On
            // same-ms/saturation branches the cached bytes stay
            // unused across retries (see the comment above the loop).
            if (!rand_seq_drawn and clock_ms_u > Generator.v7UnpackMs(old)) {
                var rand_seq: [2]u8 = undefined;
                self.randCall(&rand_seq) catch return Error.RandomError;
                rand_seq_cached = @truncate(std.mem.readInt(u16, &rand_seq, .little) & 0x0FFF);
                rand_seq_drawn = true;
            }

            const t = Generator.V7Cas.transition(old, clock_ms_u, rand_seq_cached);
            switch (t.kind) {
                .sleep => {
                    // SEC-R14-02 / PERF-12: seq saturated within the
                    // current ms — sleep precisely to the next ms
                    // boundary and retry.  bumpFallback is the
                    // PERF-40-isolated counter; its cache-line
                    // placement is enforced by the witness test.
                    self.bumpFallback();
                    const ns_now = self.clockCall();
                    const sleep_ns: u64 = if (ns_now > 0) blk: {
                        const ns_frac: u64 = @intCast(@rem(ns_now, 1_000_000));
                        break :blk 1_000_000 - ns_frac;
                    } else 500_000;
                    io_h.sleep(.fromNanoseconds(@intCast(sleep_ns)), .real) catch {};
                    continue;
                },
                .bump, .advance => {
                    if (self.v7_atomic_state.cmpxchgStrong(old, t.new_state, .acq_rel, .acquire) == null) {
                        committed_ms = Generator.v7UnpackMs(t.new_state);
                        committed_seq = Generator.v7UnpackSeq(t.new_state);
                        break;
                    }
                    // CAS lost — retry with fresh state.  The cached
                    // rand_seq remains valid: if the next iteration
                    // also takes the advance branch, reusing the same
                    // 12 bits is safe (each successful CAS emits at
                    // most one UUID with them).
                },
            }
```

Leave the `committed_ms` / `committed_seq` locals, the function prelude (lines 725-763), and the emission tail (lines 831-840) untouched.

- [ ] **Step 3: Run the full unit test suite**

Run: `zig build test 2>&1 | tail -10`
Expected: pass count = baseline + 5 (Task 2's one + Task 3's four); no regressions in the existing suite.

- [ ] **Step 4: Run integration tests**

Run: `zig build test-integration 2>&1 | tail -5`
Expected: 37/37 pass.

- [ ] **Step 5: Run the SEC-P4-A1 retry-budget test specifically**

Run: `zig build test 2>&1 | grep -E "SEC-P4-A1|SEC-P4-10|retry budget|saturation|lockfree"`
Expected: all lockfree-path tests pass — specifically any test that asserts `lockfreeFallbackCount()` increments on saturation, that the budget exhausts to `Error.InvalidTimestamp`, and that same-ms entropy is drawn at most once.

- [ ] **Step 6: Run the PERF-40 / PERF-34 witnesses one more time**

Run: `zig build test 2>&1 | grep -E "PERF-34|PERF-40"`
Expected: both pass — the refactor must not perturb `@offsetOf(Generator, "stats")`.

- [ ] **Step 7: Commit**

```bash
git add src/generator.zig
git commit -m "refactor(quality): QC-113d — rewire newV7Atomic to V7Cas.transition"
```

---

## Task 5: Perf regression gate — contention bench vs baseline

The refactor is only acceptable if multi-threaded V7 throughput does not regress by more than 2% on the 8-thread lockfree row. A larger regression means the compiler could no longer inline `transition` into the CAS loop — revert Task 4 and rework.

**Files:**
- Modify: none (measurement-only)

- [ ] **Step 1: Run the contention bench on the refactored tree**

Run: `zig build bench-contention -Doptimize=ReleaseFast -- --out /tmp/qc-113d-post-contention.json`
Expected: writes `/tmp/qc-113d-post-contention.json`.

- [ ] **Step 2: Compare against baseline**

Run: `zig build bench-compare -- /tmp/qc-113d-baseline-contention.json /tmp/qc-113d-post-contention.json`
Expected: exit code 0, report confirms 8-thread lockfree `ns_per_op` within **±2%** of baseline; `lockfree_fallbacks` differs by no more than run-to-run noise (<5% on saturation-heavy rows).

- [ ] **Step 3: Run the single-thread micro bench**

Run: `zig build bench -Doptimize=ReleaseFast -- --out /tmp/qc-113d-post-single.json`
Expected: `newV7` and `newV7AtomicThroughput` ns_per_op within ±2% of `/tmp/qc-113d-baseline-single.json`.

- [ ] **Step 4: If either bench regresses by >2%, revert Task 4 and stop**

Run: `git revert HEAD --no-edit` (reverts the Task 4 commit only; Task 2's ratchet and Task 3's pure helper stay).
Expected: refactor is abandoned with the ratchet + helper retained for a future attempt. Update `QUALITY_GAP_ANALYSIS.md` to note the regression evidence and re-defer QC-113d with the new finding.

- [ ] **Step 5: If benches are within tolerance, commit the measurement artefacts as documentation**

```bash
mkdir -p docs/evidence
cp /tmp/qc-113d-baseline-contention.json docs/evidence/qc-113d-baseline-contention.json
cp /tmp/qc-113d-post-contention.json docs/evidence/qc-113d-post-contention.json
git add docs/evidence/qc-113d-*.json
git commit -m "docs(quality): QC-113d — bench evidence (refactor within ±2% of baseline)"
```

---

## Task 6: Update gap-analysis tracker + resolved doc

**Files:**
- Modify: `docs/QUALITY_GAP_ANALYSIS.md:4`, `:39`, `:42`, `:44`, `:2586`
- Modify: `docs/GAP_ANALYSIS_RESOLVED.md:1098-1104`, `:1120`, `:1132`, `:1217`

- [ ] **Step 1: Move QC-113d from Deferred to Resolved in `docs/QUALITY_GAP_ANALYSIS.md`**

Update each of these lines:

- Line 4: change `QC-113d Deferred (rationale in \`cb0f44d\` body — ...)` to `QC-113d closed (<new commit sha>) — V7 CAS state-machine extracted into pure \`V7Cas.transition\` helper; PERF-40 + PERF-34 witnesses preserved; bench within ±2% of baseline.`
- Line 39: change `QC-113d Deferred` to `QC-113d closed`.
- Line 42: change `1 Deferred (QC-113d)` to `0 Deferred` and bump the closed count by 1.
- Line 44: delete the `_Note: QC-113 is tracked as four sub-items..._` sentence fragment about QC-113d deferral, or rewrite it to describe the resolution.
- Line 2586 (the ranked-findings row for QC-113): replace `QC-113d Deferred — see \`cb0f44d\` body...` with `QC-113d Closed <date> (<sha>) — V7Cas.transition extracted, invariants preserved.`

- [ ] **Step 2: Update `docs/GAP_ANALYSIS_RESOLVED.md`**

- Find the `### QC-113d: V7 CAS state-machine extraction [DEFERRED]` header near line 1098; change `[DEFERRED]` to `[RESOLVED]`.
- Replace the **Status** bullet with a **Resolution** bullet: `Refactored \`newV7Atomic\` to delegate the pure state-transition decision to a new \`V7Cas.transition\` helper. Retry budget, counter bumps, clock read, entropy-draw caching, and CAS publish remain in the caller. Single-word \`cmpxchgStrong\` on \`v7_atomic_state\` preserved — ABA-avoidance argument unchanged. PERF-40 + PERF-34 layout witnesses pass; \`@offsetOf(Generator, "stats")\` still a multiple of 64.`
- Add an **Evidence** bullet citing the new tests (`QC-113d V7Cas.transition:` x4 + `QC-113d: v7_atomic_state is a single u64 atomic`) and the bench artefacts in `docs/evidence/qc-113d-*.json`.
- Add a **Commits** bullet listing the 4 commits from Tasks 2, 3, 4, 5.
- Replace the **Not-resolved date** bullet with **Resolved date**.
- Line 1120 / 1132 / 1217: wherever the text says `only SEC-P4-14 (Blocked) and QC-113d (Deferred) remain`, strike the QC-113d clause.

- [ ] **Step 3: Run `zig build check` to make sure nothing in the docs references a broken test name**

Run: `make check 2>&1 | tail -5`
Expected: no build errors (docs are untested code, but the referenced test names must exist in `src/generator_test.zig`).

- [ ] **Step 4: Commit**

```bash
git add docs/QUALITY_GAP_ANALYSIS.md docs/GAP_ANALYSIS_RESOLVED.md
git commit -m "docs(quality): QC-113d — mark resolved (V7Cas extraction, invariants preserved)"
```

---

## Task 7: Final verification sweep

**Files:** none (verification-only)

- [ ] **Step 1: Run full unit tests**

Run: `zig build test 2>&1 | tail -5`
Expected: **baseline_pass + 5** pass + 1 skip (Windows-only). The 5 added tests: 1 ratchet (Task 2) + 4 transition cases (Task 3).

- [ ] **Step 2: Run integration tests**

Run: `zig build test-integration 2>&1 | tail -5`
Expected: 37/37.

- [ ] **Step 3: Cross-compile check**

Run: `make cross-compile-required 2>&1 | tail -10`
Expected: all five targets (linux-gnu x86_64, linux-gnu aarch64, windows-gnu x86_64, macos aarch64, macos x86_64) pass.

- [ ] **Step 4: Format check**

Run: `zig fmt --check src/ tests/ benchmarks/ 2>&1 | tail -5`
Expected: clean.

- [ ] **Step 5: Confirm the PERF-40 + PERF-34 witnesses are still green**

Run: `zig build test 2>&1 | grep -E "PERF-34|PERF-40|QC-113d"`
Expected: all six tests pass (PERF-34, PERF-40, the 4 V7Cas transition tests, the u64-ratchet test).

- [ ] **Step 6: Confirm the fallback counter still ticks from the lockfree path**

Run: `zig build test 2>&1 | grep -iE "lockfreeFallback|saturation"`
Expected: all lockfree saturation tests pass (the bumpFallback call in the `.sleep` arm of the switch must still fire).

- [ ] **Step 7: Push-ready check**

Run: `git log --oneline -5`
Expected: commits from Tasks 2, 3, 4, 5, 6 — five commits. No `--amend`. No `--no-verify`.

---

## Scope anti-scope (explicit NON-goals)

These are tempting scope creep that the original deferral warned against. **Do not include them in this refactor** — they belong to future, independent findings if they prove necessary.

- **Do not** split `v7_atomic_state` into two atomics. The ABA-avoidance argument rests on the single-word CAS.
- **Do not** move `stats.v7_lockfree_fallbacks` out of the nested `align(64)` sub-struct. The PERF-40 witness (offset multiple of 64, size exactly 64) enforces it.
- **Do not** move `V7Cas` into a new `src/v7_cas.zig` file. The PERF-34 witness uses `@offsetOf(Generator, ...)` and splitting into a sibling module invites layout surprises.
- **Do not** change the retry budget (4096) or the atomic ordering (`.acq_rel` / `.acquire`). SEC-P4-10/A1 and the release/acquire pairing with `saveState` / `loadState` at `src/generator.zig:577-582` depend on these exact values.
- **Do not** fold `bumpFallback` into `V7Cas`. The counter is Generator state; keeping it in the caller preserves the PERF-40 layout argument (the witness tests `@offsetOf(Generator, "stats")`, not `@offsetOf(V7Cas, ...)`).
- **Do not** add a wall-clock budget in addition to the iteration-count budget — the original deferral memo (`cb0f44d` body: _"a separate wall-clock budget would be a stronger guarantee but is more invasive; deferred"_) is a separate item. File a new PERF/SEC finding before widening scope.

---

## Rollback

If any task from 3 onward fails the invariants (PERF-40 / PERF-34 / unit tests / integration / bench ±2%), run:

```bash
git reset --hard <sha_of_Task_2_commit>
```

Task 2's ratchet (u64 state-word test) and the existing Task 1 baselines stay. Re-defer in `docs/QUALITY_GAP_ANALYSIS.md` citing the exact regression that blocked the refactor; update this plan's Go/No-Go gate to reflect whatever new trigger the next attempt would need.
