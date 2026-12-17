# @itsongit experiments (2026-12-17)

Reels ≥48 h old: 193 (65 baseline before 2026-11-01, 128 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 59 | 145 | 66.1 | 5.9 | 2.3 |
| story | 60 | 152.0 | 57.6 | 7.0 | 1.7 |

**Verdict: classic wins** (median views classic 145 vs story 152.0, skip 66.1 vs 57.6). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 31 | 143 | 71.3 | 5.8 | 2.1 |
| demo | 30 | 145.5 | 63.0 | 6.2 | 2.3 |

Within-day (B − A), 18 days: skip -5.9 pts, views -124. B had the lower skip rate on 11 of 18 days.
Median skip difference B − A: 95% interval -11.9 to -2.7 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.3 vs B 63.0, views A 143 vs B 145.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 42 | 131.0 | 63.5 | 5.8 | 1.7 |
| utility | 43 | 155 | 60.7 | 6.7 | 2.1 |
| hobby | 43 | 155 | 57.7 | 6.9 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 34 | 148.0 | 58.8 | 5.9 | 2.8 |
| evening | 43 | 137 | 63.5 | 6.1 | 1.7 |
| night | 43 | 151 | 61.2 | 6.8 | 2.1 |

## Top 5 overall

- 089-lmms: 1420 views, skip 49%, 9.2s watch, hook story, hobby
- 151-celestia: 1381 views, skip 52%, 9.9s watch, hook price, hobby
- 110-scrcpy: 1352 views, skip 51.4%, 9.7s watch, hook story, utility
- 196-playnite: 1253 views, skip 55.7%, 7.0s watch, hook story, hobby
- 062-mixxx: 1219 views, skip 63.2%, 10.2s watch, hook price, hobby
