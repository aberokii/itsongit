# @itsongit experiments (2026-12-28)

Reels ≥48 h old: 226 (65 baseline before 2026-11-01, 161 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 75 | 147 | 65.8 | 6.0 | 2.3 |
| story | 77 | 155 | 57.8 | 7.1 | 1.8 |

**Verdict: classic wins** (median views classic 147 vs story 155, skip 65.8 vs 57.8). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 39 | 151 | 69.4 | 6.3 | 2.5 |
| demo | 38 | 145.5 | 64.8 | 5.9 | 2.1 |

Within-day (B − A), 23 days: skip -4.5 pts, views -214. B had the lower skip rate on 14 of 23 days.
Median skip difference B − A: 95% interval -9.5 to -1.3 pts (negative = B better).
**Verdict: A (price) wins** (skip A 69.4 vs B 64.8, views A 151 vs B 145.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 53 | 131 | 65.4 | 5.9 | 1.7 |
| utility | 54 | 161.5 | 60.2 | 6.8 | 2.1 |
| hobby | 54 | 156.5 | 60.6 | 6.7 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 45 | 148 | 58.6 | 6.5 | 2.7 |
| evening | 54 | 147.5 | 64.1 | 6.0 | 1.8 |
| night | 54 | 155.5 | 62.2 | 6.8 | 2.1 |

## Top 5 overall

- 151-celestia: 2065 views, skip 50.1%, 10.2s watch, hook price, hobby
- 089-lmms: 1432 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1265 views, skip 55.8%, 7.1s watch, hook story, hobby
- 062-mixxx: 1259 views, skip 63.2%, 13.9s watch, hook price, hobby
