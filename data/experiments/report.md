# @itsongit experiments (2026-12-30)

Reels ≥48 h old: 232 (65 baseline before 2026-11-01, 167 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 78 | 151.0 | 66.1 | 6.1 | 2.2 |
| story | 80 | 156.5 | 57.5 | 7.1 | 1.9 |

**Verdict: classic wins** (median views classic 151.0 vs story 156.5, skip 66.1 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 40 | 151.0 | 70.1 | 6.4 | 2.5 |
| demo | 40 | 148.0 | 64.9 | 5.9 | 1.9 |

Within-day (B − A), 24 days: skip -5.1 pts, views -177. B had the lower skip rate on 15 of 24 days.
Median skip difference B − A: 95% interval -9.9 to -1.3 pts (negative = B better).
**Verdict: A (price) wins** (skip A 70.1 vs B 64.9, views A 151.0 vs B 148.0). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 55 | 132 | 65.8 | 5.9 | 1.7 |
| utility | 56 | 165.5 | 59.8 | 6.8 | 2.1 |
| hobby | 56 | 167.5 | 59.2 | 6.8 | 2.4 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 47 | 150 | 58.5 | 6.6 | 2.7 |
| evening | 56 | 149.0 | 64.2 | 6.0 | 1.8 |
| night | 56 | 157.0 | 62.1 | 6.8 | 2.1 |

## Top 5 overall

- 236-rigsofrods: 18467 views, skip 37.5%, 16.6s watch, hook story, hobby
- 151-celestia: 2263 views, skip 49.6%, 10.4s watch, hook price, hobby
- 089-lmms: 1438 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 238-opendaw: 1297 views, skip 53.2%, 7.0s watch, hook story, hobby
