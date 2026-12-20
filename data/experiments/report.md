# @itsongit experiments (2026-12-20)

Reels ≥48 h old: 202 (65 baseline before 2026-11-01, 137 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 63 | 145 | 66.1 | 6.0 | 2.3 |
| story | 65 | 149 | 57.5 | 7.1 | 1.7 |

**Verdict: classic wins** (median views classic 145 vs story 149, skip 66.1 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 33 | 143 | 71.3 | 5.8 | 2.1 |
| demo | 32 | 145.5 | 63.1 | 6.1 | 2.3 |

Within-day (B − A), 19 days: skip -6.0 pts, views -116. B had the lower skip rate on 12 of 19 days.
Median skip difference B − A: 95% interval -11.1 to -2.1 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.3 vs B 63.1, views A 143 vs B 145.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 45 | 131 | 65.2 | 5.8 | 1.7 |
| utility | 46 | 154.5 | 59.8 | 6.7 | 2.0 |
| hobby | 46 | 156.5 | 58.1 | 6.7 | 2.3 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 37 | 147 | 59 | 6.1 | 2.7 |
| evening | 46 | 136.0 | 63.6 | 6.1 | 1.7 |
| night | 46 | 150.5 | 61.3 | 6.8 | 2.1 |

## Top 5 overall

- 151-celestia: 1498 views, skip 52.5%, 9.8s watch, hook price, hobby
- 089-lmms: 1425 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1354 views, skip 51.4%, 9.7s watch, hook story, utility
- 196-playnite: 1258 views, skip 55.7%, 7.0s watch, hook story, hobby
- 062-mixxx: 1237 views, skip 63.1%, 10.2s watch, hook price, hobby
