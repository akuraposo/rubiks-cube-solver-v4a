# Rubik's Cube Solver — two-phase, deepened

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/akuraposo/rubiks-cube-solver-v4a/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/akuraposo/rubiks-cube-solver-v4a/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A from-scratch two-phase (Kociemba) Rubik's Cube solver for the make.fun bounty
**"Build the best Rubik's Cube solver"**. One program (`main.ts`, Node 22,
stdlib only) answers all 10 cubes of a set in a single run, well inside the
60-second wall budget, deterministically: the search is cut off only by a
fixed node budget, never by the wall clock, so two runs write byte-identical
solutions.

## Approach A, deepened: faster search, phase-2 transposition table, three axes

- **Phase 1** reaches the subgroup H (all corners and edges oriented, the four
  middle-slice edges in the middle layer). It runs as iterative deepening over
  the phase-1 depth, up to `MAX_D1 = 16`, so shallow solutions are found first
  and deeper levels are explored only while budget remains.
- **Pruning** uses three combined tables, all built once at startup by BFS:
  twist+flip (2187 × 2048), twist+slice (2187 × 495) and flip+slice
  (2048 × 495). The heuristic is the max of the three, which captures how
  fixing the orientation disturbs the slice and vice versa — strictly stronger
  than the usual max of separate twist/flip/slice tables.
- **Phase 2** solves inside H with the 10 moves {U, D}×{, 2, '} + {R2, L2, F2,
  B2}, pruned by two combined tables (slice+corner and slice+edge, each
  24 × 40320) and run as iterative deepening, so the suffix found for each
  subgroup state is its shortest.
- **Phase-2 transposition table.** A state (corner perm, edge perm, slice
  perm, previous face) that was already searched exhaustively with at least
  as many moves remaining is never searched again. Entries store the exact
  state key and the remaining depth they were cleared with, so pruning is
  exact — a hash collision can only cost a slot, never a wrong prune.
- **Three axes.** The same search runs three times per cube: once on the cube
  as-is (U/D phase-1 axis) and once on each of two face-relabeled copies (F/B
  axis, L/R axis). Relabeling (not a rotation — a rotation moves the centres
  out of the reachable orbit) maps the cube group to itself, so the relabeled
  cube is a genuine cube and its solution maps back through the inverse face
  cycle; each axis explores a different population of subgroup states. Later
  axes only have to beat the best solution found so far, and the L/R axis is
  skipped entirely when the best is already short, so the budget concentrates
  where it can still help. Unspent budget rolls over to the next cube.
- **Speed.** The hot loops use flat typed arrays and precomputed move tables,
  the Lehmer-code helpers count with a bitmask popcount table, and the
  subgroup coordinates are replayed on scratch arrays with no allocation —
  about 15M search nodes per second on one CPU.
- A compression pass merges adjacent same-face moves across the phase
  boundary and is verified by replaying the moves on the cube.

## Local results

Graded locally with the kit scorer on the practice set and on extra sets drawn
with the kit's own generator (scores out of 1,000,000; house baseline
two-phase 1.0.0: 564,967; previous entry v3: 719,562 on practice).

| set | score | avg moves |
| --- | --- | --- |
| practice (kit) | 742,238 | 18.10 |
| s1 (generated) | 746,065 | 18.20 |
| s2 (generated) | 723,350 | 18.90 |
| s3 (generated) | 720,092 | 19.00 |
| set-a (generated) | 739,645 | 18.70 |
| set-b (generated) | 787,300 | 18.10 |
| v4a-a (generated) | 760,153 | 18.10 |
| v4a-b (generated) | 741,703 | 18.30 |

Mean over the 8 sets: 745,068 (avg 18.44 moves). On the four sets the previous
entry v3 was also measured on (practice, s1–s3), v4a scores 732,936 against
v3's 723,570. Two cubes on set-b are solved at or under par (1,000 points
each). One run takes ~30 s of CPU time (table build ~2 s), well inside the
60-second wall budget; two runs write byte-identical solutions (deterministic).

## Files

- `main.ts` — the whole solver (entrypoint, run as `node /bot/main.ts`).
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the payout wallet.
