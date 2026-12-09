# 64-Maze Blitz: Fastest Python Solver Wins

For each maze in a batch, the fewest 4-directional steps from `S` to `E`,
or `-1` if `E` cannot be reached. Entry for the
[64-Maze Blitz: Fastest Python Solver Wins](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
bounty on make.fun. Prize $2; deadline 08:00 WIB, 15 December 2026.

![64-Maze Blitz: Fastest Python Solver Wins](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)
![Rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/thommyfif/maze-blitz-64/rank.svg)
![Reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/thommyfif/maze-blitz-64/reward.svg)

## How it works

`main.py` (Python 3.13, standard library only, no network) reads the batch
from `/input/<id>.in` and writes one answer per maze to `/output/<id>.out`
(mode 0644). When `/input` holds no `.in` file it reads the batch from
standard input and prints the answers instead, so the listing's
free-sample check works too.

The solver is a bidirectional breadth-first search over one flat bytearray
grid padded with a wall border (no bounds checks, plain index arithmetic),
with a single signed distance list holding both searches at once
(positive = reached from `S`, negative = reached from `E`). It expands
one whole level at a time, always from the side whose frontier is smaller,
so the first meeting of the two searches is the shortest path — and
unreachable cases with a pocketed `S` or `E` are proven after a few levels
instead of a full-grid comb.

## Verification (9 December 2026, this machine)

- All 3 public examples match the kit's reference outputs exactly
  (`ex1-brief`, `ex2-edges`, `p1-practice`).
- 2,995 random mazes of every kind (open, random walls, dense walls,
  serpentine corridors, walled pockets, 2×N / N×2, 2×2) agree with an
  independent single-sided reference BFS: 0 mismatches.
- Timing against the 0.75 s per-case cap, Python start included: practice
  test 0.053 s wall; a synthetic worst case of 17 open 120×120 mazes
  (~245,000 cells) 0.097 s. Both well inside one third of the cap, which
  is the margin the sealed test-pack rules ask for.
