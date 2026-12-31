# @itsongit experiments (2026-12-31)

Reels ≥48 h old: 235 (65 baseline before 2026-11-01, 170 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 80 | 151.5 | 66.1 | 6.2 | 2.2 |
| story | 81 | 155 | 57.5 | 7.1 | 1.9 |

**Verdict: classic wins** (median views classic 151.5 vs story 155, skip 66.1 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 41 | 151 | 71.1 | 6.5 | 2.4 |
| demo | 41 | 152 | 64.8 | 6.1 | 1.9 |

Within-day (B − A), 25 days: skip -6.2 pts, views -166. B had the lower skip rate on 16 of 25 days.
Median skip difference B − A: 95% interval -11.0 to -1.3 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.1 vs B 64.8, views A 151 vs B 152). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 56 | 132.5 | 65.9 | 6.0 | 1.7 |
| utility | 57 | 165 | 59.8 | 6.9 | 2.1 |
| hobby | 57 | 178 | 58.3 | 6.8 | 2.4 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 48 | 151.0 | 58.5 | 6.7 | 2.7 |
| evening | 57 | 149 | 64.8 | 6.1 | 1.7 |
| night | 57 | 158 | 61.3 | 6.9 | 2.1 |

## Top 5 overall

- 236-rigsofrods: 18712 views, skip 37.5%, 16.6s watch, hook story, hobby
- 151-celestia: 2328 views, skip 49.2%, 10.6s watch, hook price, hobby
- 089-lmms: 1439 views, skip 49%, 9.3s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 238-opendaw: 1304 views, skip 53.4%, 7.0s watch, hook story, hobby
