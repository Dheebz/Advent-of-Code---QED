# aoc_qed

Advent of Code solved in [QED](../qed). Every function says what goes in
(`req`), what must happen (`spec`: the puzzle's examples, rejections of bad
input, and general assertions where they're worth writing down), and how it
happens (`imp`). The checker runs all of it against the implementation.

```sh
./aoc check 2026 1         # verify and report day 1
./aoc check 2026           # ... or the whole year
./aoc strict 2026 1        # anything short of Q.E.D. fails
./aoc run 2026 1 2         # just run part 2 on inputs/2026/day01.txt
```

`inputs/` is gitignored: put your own puzzle input in `inputs/YEAR/dayNN.txt`.
`examples/` holds the puzzle examples, which the specs `embed` at compile time.

## Progress

| Year | Day | Title | Examples | Rejects | General | Differential vs Python |
| --- | --- | --- | --- | --- | --- | --- |
| 2026 | 01 | Dusty Shed | 19/19 | 2/2 | — | 400/400 |
| 2026 | 02 | Fulminating Farmland | 28/28 | 6/6 | 2 unproven | 300/300 |
| 2026 | 03 | Foggy Forest | 24/24 | 4/4 | 1 unproven | 300/300 |
| 2026 | 04 | Perilous Pier | 23/23 | 5/5 | 2 unproven | 300/300 |
| 2026 | 05 | Rhythmic Factory | 40/40 | 6/6 | 1 unproven | 300/300 |
| 2026 | 06 | Obscured Airfield | 55/55 | 13/13 | 1 proven, 4 unproven | 400/400 |
| 2026 | 08 | Word Pass | 31/31 | 5/5 | 3 unproven | 300/300 |
| 2026 | 09 | Peaceful Parlor | 47/47 | 4/4 | — | 310/310 (incl. 100×100 boards) |
| 2026 | 11 | Sprawling Warehouse | 45/45 | 6/6 | 3 unproven | 1000/1000 |

Bad input is part of the spec. Validation lives in `req`, often as a call to a
small checker function, and `rejects f(bad)` proves it's refused. A crash
never counts as a rejection.

The general assertions are over `str` and list inputs, which can't be swept
exhaustively, so they're checked on every example input and reported
**unproven**: held on N inputs, nothing claimed beyond them. That's why the
whole year passes `check` and fails `strict`. Day 6's one PROVEN is
`any_orientation(o: u8)` with `req { o < 8; }`: all eight spins and flips of
the example grid, checked exhaustively, because that domain is small enough
to sweep.

Day 7 (exact fractions) and days 10 and 12 (priority queues) are waiting on
language features.
