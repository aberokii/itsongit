# @itsongit experiments (2026-12-19)

Reels ≥48 h old: 199 (65 baseline before 2026-11-01, 134 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 62 | 144.0 | 65.9 | 6.0 | 2.3 |
| story | 63 | 149 | 57.5 | 7.0 | 1.7 |

**Verdict: classic wins** (median views classic 144.0 vs story 149, skip 65.9 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 32 | 141.0 | 71.3 | 5.8 | 2.1 |
| demo | 32 | 145.5 | 63.1 | 6.2 | 2.3 |

Within-day (B − A), 19 days: skip -5.9 pts, views -113. B had the lower skip rate on 12 of 19 days.
Median skip difference B − A: 95% interval -11.3 to -2.8 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.3 vs B 63.1, views A 141.0 vs B 145.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 44 | 131.0 | 64.5 | 5.8 | 1.7 |
| utility | 45 | 155 | 59.8 | 6.7 | 2.0 |
| hobby | 45 | 155 | 57.8 | 6.7 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 36 | 147.5 | 59.3 | 6.1 | 2.7 |
| evening | 45 | 135 | 63.5 | 6.1 | 1.7 |
| night | 45 | 151 | 61.2 | 6.8 | 2.1 |

## Top 5 overall

- 151-celestia: 1444 views, skip 52.2%, 9.9s watch, hook price, hobby
- 089-lmms: 1423 views, skip 49.1%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1353 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1258 views, skip 55.7%, 7.0s watch, hook story, hobby
- 062-mixxx: 1228 views, skip 63.2%, 10.2s watch, hook price, hobby
