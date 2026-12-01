# Fuze4 Fuzzing — Round 2 Progress: 5 More Crashes, One New Anomaly

**Date:** 2026-11-24
**Device:** Nintendo Switch 2, firmware 23.5.0 — Fuze4 (Switch 1) running via backwards compatibility
**Type:** Fuzzing
**Result:** Progress — 5 crashes, 1 anomaly

> **Update (2026-11-30):** Round 2 is complete — see [Fuze4 Fuzzing — Round 2 Complete](2026-11-30-fuze4-round2-complete.md) for the Test 25 follow-ups, Tests 26–27, and the final tally.

## What I did

Round 2 (Tests 14–27) probes the neighbours of the Test 11 vector bug, the unobserved array write from Test 3, and Fuze string slicing/indexing with negative and wild ranges. All tests run manually, one fresh project per test, triaged as ERROR (Fuze caught it cleanly), WRONG (impossible output), CRASH, or FREEZE.

## Results

| # | Test | Result |
| --- | --- | --- |
| 14 | Plain-array negative write, neighbour check | Clean — neighbour array untouched, len stayed 3 |
| 15 | One-past-the-end array write | Clean — normal array growth, len 3 → 4 |
| 16 | 3-element vector negative write | **CRASH** |
| 17 | 2-element vector negative write | **CRASH** |
| 18 | Wrong-type vector write | Clean error — type checked before the write |
| 19 | Compound assignment `v[-1] += 1` | Clean error — read path is bounds-checked |
| 20 | Float index `v[-1.5] = 99` | **CRASH** |
| 21 | Vector nested in an array | **CRASH** |
| 22 | Vector inside a struct | **CRASH** |
| 23 | String slices, reversed/wild ranges | Clean — slice path is bounds-checked |
| 24 | Single-character string reads | Clean — reads wrap/check correctly |
| 25a | String write `s[-1] = "Z"` (first half) | Clean error, with an anomaly — see below |

## The finding, extended: one shared unchecked vector write

Tests 16, 17, 20, 21, and 22 all crash Fuze to the Switch OS "the software needed to close" screen — the same crash as Test 11. The negative write crashes 2-, 3-, and 4-element vectors, with a float index (`v[-1.5] = 99`), and through every container a vector can live in: a bare variable, inside an array, inside a struct. The missing bounds check sits in one shared vector write routine.

Tests 18 and 19 pin down exactly where the check is missing. A wrong-type value (`v[-1] = "boom"`) is refused with Fuze's handled error "expected number, got string" — the write path validates the value's type first, then skips the index check. Compound assignment (`v[-1] += 1`) is refused with the handled error "Vector index out of bounds. (Vector size: 4, index: -1)" — `+=` reads before writing, and the read path is checked. Only the plain `=` vector write is unguarded.

Tests 14 and 15 close Round 1 Test 3's open question: the silent plain-array negative write does not observably corrupt a neighbouring array, and a one-past-the-end array write is just normal growth. The unchecked-write bug remains vector-specific.

## The new anomaly: string writes validate a garbage index

Test 25a: `s = "ABC"; s[-1] = "Z"` stopped with Fuze's handled error "String index out of bounds. (String length: 3, index: 1793081975)". The string write path does bounds-check and refuses the write — no crash, no corruption — but the index it checked is a garbage number, not -1 and not the wrapped 2 the read path uses (Test 24 showed `s[-1]` reads the last character by design). The write path appears to compute its index from the wrong place and validates that instead.

(An earlier attempt at this test failed before running: a stray `'` character at line 1, column 1 — a typo, not a result.)

## What's next

Tests 26 (normalize a zero vector) and 27 (absurd string slice length) are still to run, plus the Test 25 follow-ups: re-run `s[-1] = "Z"` once to see whether the garbage index changes between runs, and run the `s[100] = "Z"` half to see whether a positive index is reported correctly.

**All of these were run on 2026-11-30 — see the [Round 2 Complete entry](2026-11-30-fuze4-round2-complete.md).**

## Tally so far (Tests 14–25a)

5 crashes (Tests 16, 17, 20, 21, 22 — all the same unchecked vector write), 6 clean / clean-error results (Tests 14, 15, 18, 19, 23, 24), 1 anomaly (Test 25a — clean error, garbage index).

## Standing rules

No Fuze4 updates — an update could patch the bug. "Don't share" on any crash-data prompt. A crash on 23.5.0 is a stage-one signal only: any code execution gained inside Fuze would stay inside the game sandbox.
