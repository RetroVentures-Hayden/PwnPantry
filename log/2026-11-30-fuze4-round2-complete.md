# Fuze4 Fuzzing — Round 2 Complete: One Bug, Every Vector, Plus a String Quirk

**Date:** 2026-11-30 (tests run 2026-11-24 and 2026-11-30)
**Device:** Nintendo Switch 2, firmware 23.5.0 — Fuze4 (Switch 1) running via backwards compatibility
**Type:** Fuzzing
**Result:** Finding

## What I did

Mid-round progress (Tests 14–25a) was logged in the [Round 2 Progress entry](2026-11-24-fuze4-round2-progress.md); this entry completes the round.

Round 2 (Tests 14–27) went after the neighbours of Round 1's Test 11 crash — the negative-index vector write — to find out how far the bug reaches, and probed Fuze's string slicing and indexing with negative and wild ranges while I was in there. All tests typed in by hand, one fresh project per test, triaged as ERROR (Fuze caught it cleanly), WRONG (impossible output), CRASH, or FREEZE.

## Results

| # | Test | Result |
| --- | --- | --- |
| 14 | Plain-array negative write, neighbour check | Clean — neighbour array untouched, len stayed 3 |
| 15 | One-past-the-end array write | Clean — normal array growth, len 3 → 4 |
| 16 | 3-element vector negative write | **CRASH** |
| 17 | 2-element vector negative write | **CRASH** |
| 18 | Wrong-type vector write `v[-1] = "boom"` | Clean error — value type is checked before the write |
| 19 | Compound assignment `v[-1] += 1` | Clean error — the read path is bounds-checked |
| 20 | Float index `v[-1.5] = 99` | **CRASH** |
| 21 | Vector nested in an array `a[0][-1] = 99` | **CRASH** |
| 22 | Vector inside a struct `s.v[-1] = 99` | **CRASH** |
| 23 | String slices, reversed/wild ranges | Clean — slice path is bounds-checked |
| 24 | Single-character string reads | Clean — negative reads wrap by design, wild reads error |
| 25a | String write `s[-1] = "Z"` | Clean error, with an anomaly — see below |
| 25b | String write `s[100] = "Z"` | Clean error — index reported correctly |
| 26 | Normalize a zero vector | Clean — `{ nan, nan, nan, nan }`, dot product 0 |
| 27 | Absurd string slice `s[0:2000000000]` | Clean error — slice bounds-checked, no crash |

**Final tally: 5 crashes, 9 clean, 1 anomaly.**

## The finding, extended: the unchecked write is in the shared vector path

Every crash in this round is the same bug as Test 11. The negative write crashes 2-, 3-, and 4-element vectors (Tests 16, 17) — every vector size Fuze supports. It crashes with a float index, `v[-1.5] = 99` (Test 20): the float is converted without complaint and lands in the same unguarded path. And it crashes through every container a vector can live in — a bare variable, inside an array (Test 21), inside a struct (Test 22). The missing bounds check is in the one shared vector-element write routine, not in any single way of reaching it.

Tests 18 and 19 pin down exactly where the check is missing. A wrong-type value is refused with Fuze's handled error "expected number, got string" — the write path validates the value's type first, and *then* skips the index check. Compound assignment is refused with "Vector index out of bounds. (Vector size: 4, index: -1)" — `+=` reads before it writes, and reads are checked. Only the plain `=` write goes through unguarded.

Tests 14 and 15 also close Round 1's open question: the silent plain-array negative write from Test 3 does not observably corrupt a neighbouring array, and a one-past-the-end array write is just normal growth. The unchecked-write bug remains vector-specific.

## The anomaly, resolved: negative string writes validate a garbage index

Test 25a errored cleanly both times it ran — but the index in the error message was garbage, and *different* garbage each run:

- First run: "String index out of bounds. (String length: 3, index: 1793081975)"
- Re-run: "String index out of bounds. (String length: 3, index: 228606583)"

So the negative string-write path doesn't validate the index it's given (-1), or the wrapped index the read path uses (2, per Test 24) — it validates a non-deterministic value read from the wrong place. Both times the garbage happened to be out of bounds, so the write was refused and nothing was corrupted. Test 25b shows the positive path is fine: `s[100] = "Z"` reported its index correctly as 100. The bug is specific to negative indices on string writes: the bounds check exists, but on the negative path it checks a meaningless number.

## The rest held up

Strings are otherwise well-guarded: slices with reversed and wild ranges error cleanly (Test 23), single-character reads wrap or error correctly (Test 24), and a two-billion-character slice request is refused (Test 27 — Fuze even reports the slice end as 2000000001, one more than typed, so it stores slice ends as end+1 internally; the check works anyway). Normalizing a zero vector produces NaN components and carries on (Test 26) instead of dividing by zero into a crash.

## Honest framing

Same as Round 1: a crash is not an exploit. Round 2's value is precision — the vector bug is now mapped to one shared write routine, reachable every way a vector can be stored, and the string anomaly is characterised (negative-path only, garbage validation value, no observed corruption). On firmware 23.5.0, anything gained inside Fuze4 stays in the game sandbox regardless; the stage-two escape is patched. This is stage-one research, documented as found.

## What's next

Open questions a Round 3 could chase: whether the vector write lands anywhere observable before the crash, and whether the string-write garbage index can ever land in range. No Fuze4 updates in the meantime — an update could patch the bug — and crash data stays unshared.
