# @itsongit experiments (2026-12-14)

Reels ≥48 h old: 184 (65 baseline before 2026-11-01, 119 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 54 | 144.0 | 65.9 | 6.0 | 2.3 |
| story | 56 | 156.0 | 57.5 | 7.2 | 1.8 |

**Verdict: classic wins** (median views classic 144.0 vs story 156.0, skip 65.9 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 28 | 146.0 | 71.2 | 5.8 | 2.7 |
| demo | 28 | 142.0 | 63.0 | 6.2 | 2.2 |

Within-day (B − A), 16 days: skip -5.6 pts, views -120. B had the lower skip rate on 10 of 16 days.
Median skip difference B − A: 95% interval -13.7 to -2.1 pts (negative = B better).
**Verdict: A (price) wins** (skip A 71.2 vs B 63.0, views A 146.0 vs B 142.0). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 39 | 132 | 63.4 | 5.9 | 1.7 |
| utility | 40 | 158.0 | 59.8 | 6.8 | 2.0 |
| hobby | 40 | 156.5 | 57.6 | 7.0 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 31 | 148 | 58.5 | 5.8 | 2.9 |
| evening | 40 | 145.5 | 63.0 | 6.2 | 1.8 |
| night | 40 | 149.0 | 61.1 | 6.8 | 2.1 |

## Top 5 overall

- 089-lmms: 1418 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1343 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1210 views, skip 63.2%, 10.2s watch, hook price, hobby
- 182-nam: 1050 views, skip 57.7%, 8.0s watch, hook story, hobby
- 151-celestia: 1017 views, skip 53.3%, 9.6s watch, hook price, hobby
