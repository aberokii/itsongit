# @itsongit experiments (2026-12-27)

Reels ≥48 h old: 223 (65 baseline before 2026-11-01, 158 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 74 | 146.0 | 65.6 | 6.1 | 2.2 |
| story | 75 | 155 | 57.5 | 7.2 | 1.8 |

**Verdict: classic wins** (median views classic 146.0 vs story 155, skip 65.6 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 38 | 150.0 | 69.0 | 6.4 | 2.5 |
| demo | 38 | 145.5 | 64.8 | 5.9 | 2.2 |

Within-day (B − A), 23 days: skip -4.5 pts, views -214. B had the lower skip rate on 14 of 23 days.
Median skip difference B − A: 95% interval -9.1 to -1.0 pts (negative = B better).
**Verdict: A (price) wins** (skip A 69.0 vs B 64.8, views A 150.0 vs B 145.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 52 | 131.5 | 65.3 | 5.8 | 1.8 |
| utility | 53 | 158 | 59.8 | 6.8 | 2.1 |
| hobby | 53 | 155 | 60.1 | 6.7 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 44 | 149.0 | 58.5 | 6.5 | 2.7 |
| evening | 53 | 145 | 63.5 | 6.1 | 1.7 |
| night | 53 | 155 | 61.6 | 6.9 | 2.1 |

## Top 5 overall

- 151-celestia: 2065 views, skip 50.1%, 10.2s watch, hook price, hobby
- 089-lmms: 1432 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1265 views, skip 55.8%, 7.1s watch, hook story, hobby
- 062-mixxx: 1259 views, skip 63.2%, 13.9s watch, hook price, hobby
