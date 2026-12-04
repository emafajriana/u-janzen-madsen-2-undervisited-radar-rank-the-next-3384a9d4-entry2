# Undervisited Radar — Rank the Next Roblox Breakout

[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/emafajriana/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4-entry2/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/emafajriana/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4-entry2/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![competition](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

An offline forecaster for the make.fun bounty
[u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4).
For each snapshot in `/input/<id>.in` it writes `/output/<id>.out` with a
ranked shortlist of the games under 25,000 visits most likely to pass
100,000 visits within the following 30 days — at most 10 ids, likeliest
first. Node 22, standard library only, no network, deterministic.

## The model

A log-odds score per eligible game, calibrated on the kit's 13 public
practice snapshots (2,326 eligible games with known outcomes). Terms are
log-odds contributions measured on that data:

- **Steady growers** (every day nonzero, log slope > 0.08, last-7-day
  rate > 100): slope bucket, first-half slope, rate sweet spot
  600–1,000/day, required multiplier 3–5x to reach 100k, momentum band
  (last 3 days at 1.2–2.2x the 3 days before).
- **Mid-age growers** (7–13 nonzero days, slope over nonzero days
  > 0.08): same scoring, base −0.5.
- **New launches** (age ≤ 6, last-3-day rate > 150): base −1.5 plus
  quality, a first-day bonus, and a **+0.6 proven-launch bonus** for the
  cell with ≥ 3 observed days, a sustained 600–1,500/day and favorites
  share ≥ 7% (broke out 4 of 12 in practice against a 4.9% base rate).
- **Quality** inside every tier: favorites share (< 3% → −2.1, ≥ 9% →
  +0.9) and session length (≥ 12 min positive, < 8 min negative).
- **Peak-sustained rescue (+3.2)**: a big near-target grower whose last
  3 days run at ≥ 70% of its best day, with momentum 1.2–2.2 and
  favorites ≥ 4% — the cell's sustained members behaved like breakouts
  while the rest of the cell went 0-for-54. Slow-slope growers with
  that shape are routed into the full grower score.
- **Distance penalty**: needing an 8–15x multiplier scores −0.6 (that
  band broke out 11% against 27% for the 3–5x sweet spot).
- **Hard rejects**: fading spike (best day old and > 2.5x the recent
  average), late surge (slope arrived only in the last week), a launch
  already over 1,500/day, a steady grower older than 80 days.
- **Week kind**: platform drift (second-half over first-half daily
  total across the snapshot). At or below 1.07 the week is a
  no-breakout week and the answer is an empty list.

The list is every game scoring ≥ 0, best first, ties by descending id,
at most 10.

## Local results

Official checker and local grading on the 13 public examples:
**13/13 pass, 100/100 dev points.**

| case | score | case | score |
| --- | --- | --- | --- |
| ex1 | 1.000 | p07 | 0.638 |
| p01 | 0.765 | p08 | 0.864 |
| p02 | 0.613 | p09 | 0.795 |
| p03 | 0.704 | p10 | 1.000 |
| p04 | 0.699 | p11 | 1.000 |
| p05 | 0.637 | p12 | 1.000 |
| p06 | 0.567 | | |

Repeat runs are byte-identical; runtime is a fraction of the 2 s
per-case cap. Edge cases: an empty games list, an all-ineligible
snapshot and an all-flat snapshot each answer `{"ranked":[]}`.

## Running it

The grader places snapshots in `/input` and reads answers from
`/output`. With no `/input` directory present, the program reads one
snapshot from stdin and writes the answer to stdout:

```
node main.ts < snapshot.json
```

## License

MIT — see `LICENSE`.

