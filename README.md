# Breakout Radar — momentum ranker for undervisited Roblox games

Entry for make.fun's **Undervisited Radar: Rank the Next Roblox Breakout**
($500, 15 paid places): an offline Python program that reads one snapshot
of Roblox game records and ranks the under-25,000-visit games most likely
to pass 100,000 visits within the following 30 days.

Competition: https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4

## How it runs

The grader runs `main.py` (Python 3.13, stdlib only, no network) once per
test case. It reads the snapshot from `/input/<id>.in` and writes its answer
to `/output/<id>.out` as `{"ranked": ["g123", ...]}` — at most 10 ids, each
an eligible game in that snapshot, likeliest first. An empty list is a
valid answer, and the right one for a week where nothing breaks out.
One case runs in ~0.1s, far inside the 2s cap, and two runs write identical
bytes (fully deterministic).

## How it ranks

For every eligible game it projects visits 30 days out:

- **Level** — median of the last 3 daily counts (a median, so one viral
  day cannot inflate it).
- **Growth** — per-day growth from the median daily count of the second
  half of the 14-day window versus the first half; medians make it immune
  to single-day spikes, which fade within days instead of compounding.
- **Projection** — geometric sum over 30 days, clipped to [-0.03, +0.13]
  daily growth. Uncapped growth lets spike days invent phantom visits.
- **Spike guard** — a biggest day over twice the recent level, with the
  last three days disagreeing, zeroes the growth: that game had its day.
- **Launches** — games with four or fewer nonzero days have no usable
  trend; in a viral week they keep their own short-history growth, in any
  other week they are projected flat.
- **Quality** — favorites share and session length (staying power) nudge
  the ranking, as does consistency of the last three days.

**Week gate.** The kind of week is read off the snapshot itself: the
median daily growth of the established games (25,000+ visits) and the
whole platform's drift (second week vs first). When both are weak the week
is one where nothing breaks out, and the only scoring answer is the empty
list. When the platform is viral, launches are ranked too and up to 10
games may be listed; in a quiet week at most 6.

## Validation (kit's official checker, 13 public examples)

| Case | Week | Score | Bar | Result |
| --- | --- | --- | --- | --- |
| ex1 | worked example | 1.000 | 1.0 | pass |
| p01 | quiet | 0.613 | 0.4 | pass |
| p02 | quiet | 0.613 | 0.4 | pass |
| p03 | quiet | 0.765 | 0.4 | pass |
| p04 | normal | 0.509 | 0.4 | pass |
| p05 | normal | 0.509 | 0.4 | pass |
| p06 | normal | 0.412 | 0.4 | pass |
| p07 | viral | 0.606 | 0.4 | pass |
| p08 | viral | 0.824 | 0.4 | pass |
| p09 | viral | 0.562 | 0.4 | pass |
| p10 | no breakout | 1.000 | 0.4 | pass (empty list) |
| p11 | no breakout | 1.000 | 0.4 | pass (empty list) |
| p12 | no breakout | 1.000 | 0.4 | pass (empty list) |

12/12 practice snapshots pass at the 0.4 bar (mean score 0.70), plus the
worked example at 1.0. The thresholds were calibrated on these practice
snapshots only; the hidden snapshots are simulated by make.fun and are not
in this repository.

## Files

- `main.py` — the entry (the whole program)
- `README.md` — this file
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file naming the payout wallet
