# @itsongit experiments (2027-01-01)

Reels ≥48 h old: 238 (65 baseline before 2026-11-01, 173 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 81 | 152 | 66 | 6.3 | 2.2 |
| story | 83 | 155 | 58 | 7.1 | 1.8 |

**Verdict: classic wins** (median views classic 152 vs story 155, skip 66 vs 58). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 42 | 151.0 | 70.2 | 6.5 | 2.5 |
| demo | 41 | 152 | 64.7 | 6.1 | 1.9 |

Within-day (B − A), 25 days: skip -6.1 pts, views -168. B had the lower skip rate on 16 of 25 days.
Median skip difference B − A: 95% interval -10.9 to -1.5 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 70.2 vs B 64.7, views A 151.0 vs B 152). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 57 | 132 | 66.1 | 5.9 | 1.7 |
| utility | 58 | 164.5 | 60.2 | 6.8 | 2.0 |
| hobby | 58 | 179.0 | 59.2 | 6.8 | 2.4 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 49 | 150 | 58.6 | 6.6 | 2.6 |
| evening | 58 | 149.5 | 64.1 | 6.1 | 1.9 |
| night | 58 | 157.0 | 62.1 | 6.8 | 1.9 |

## Top 5 overall

- 236-rigsofrods: 18823 views, skip 37.6%, 16.6s watch, hook story, hobby
- 151-celestia: 2372 views, skip 49.1%, 10.6s watch, hook price, hobby
- 089-lmms: 1440 views, skip 49%, 9.3s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 238-opendaw: 1310 views, skip 53.3%, 7.0s watch, hook story, hobby
