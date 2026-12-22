# aoc_qed

Advent of Code solved in QED. Each solution keeps its input requirements
(`req`), examples and assertions (`spec`), and implementation (`imp`) together.

**2026 · 12/12 days pass `check`.** All 23 puzzle parts run on the bundled
examples and match the Python solutions. Day 12 has only one part.

## Run a solution

The `./aoc` script expects a QED checkout at `../qed` and uses Cargo to build
the compiler if needed. Set `QED_REPO` to another checkout or `QED` to the
path of an existing `qed` executable.

```sh
./aoc check 2026                                  # summary for all days
./aoc check 2026 7                                # detailed report for day 7
./aoc run 2026 1 2 examples/2026/day01.txt        # 193050
./aoc run 2026 6 2 examples/2026/day06-part2.txt  # 40,52
```

The specs `embed` the files in [examples/2026](examples/2026). Day 6 uses a
separate example for part 2 because the small grid lacks light 2026.

For personal inputs, save your file as `inputs/YEAR/dayNN.txt` and omit the
path. For example, `./aoc run 2026 1 2` reads `inputs/2026/day01.txt`. Git
ignores the `inputs/` directory.

## 2026 progress

| Day | Solution | Examples | Rejects | General assertions | Inputs matching Python |
| --- | --- | ---: | ---: | --- | ---: |
| 01 | [Dusty Shed](2026/day01.qed) | 19/19 | 2/2 | — | 400/400 |
| 02 | [Fulminating Farmland](2026/day02.qed) | 28/28 | 6/6 | 2 unproven | 300/300 |
| 03 | [Foggy Forest](2026/day03.qed) | 24/24 | 4/4 | 1 unproven | 300/300 |
| 04 | [Perilous Pier](2026/day04.qed) | 23/23 | 5/5 | 2 unproven | 300/300 |
| 05 | [Rhythmic Factory](2026/day05.qed) | 40/40 | 6/6 | 1 unproven | 300/300 |
| 06 | [Obscured Airfield](2026/day06.qed) | 55/55 | 13/13 | 1 proven, 4 unproven | 400/400 |
| 07 | [Lava Flows](2026/day07.qed) | 69/69 | 11/11 | 6 unproven | 300/300 |
| 08 | [Word Pass](2026/day08.qed) | 31/31 | 5/5 | 3 unproven | 300/300 |
| 09 | [Peaceful Parlor](2026/day09.qed) | 47/47 | 4/4 | — | 310/310 |
| 10 | [Icy Expanse](2026/day10.qed) | 48/48 | 6/6 | 2 unproven | 300/300 |
| 11 | [Sprawling Warehouse](2026/day11.qed) | 45/45 | 6/6 | 3 unproven | 1,000/1,000 |
| 12 | [Unfathomable Workshop](2026/day12.qed) | 63/63 | 7/7 | 3 unproven | 300/300 |
| **Total** | **12 days** | **492/492** | **75/75** | **1 proven, 27 unproven** | **4,510/4,510** |

The Python column counts generated inputs from a separate local comparison.
All 8,420 results matched. Both parts ran on each input except for Day 12
and 300 smaller Day 6 grids, which only exercised part 1. Day 9 included
ten 100×100 boards.

## What passes

- `./aoc check 2026` passes all examples and rejection checks, including
  those for helper functions. A `rejects` check requires an input refusal.
  A crash never counts.
- `./aoc strict 2026` exits with code 2. Every day has functions whose
  correctness QED hasn't established for all allowed inputs. All 27 unproven
  assertions held on the inputs checked. Day 6's `any_orientation` is proven
  because QED tried all eight rotations and reflections of the example grid.
- `./aoc build 2026` verifies the solutions, then exits with code 1 because
  QED has no native backend yet. `./aoc run` uses the reference interpreter.
