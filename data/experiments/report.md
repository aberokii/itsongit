# @itsongit experiments (2026-12-18)

Reels ≥48 h old: 196 (65 baseline before 2026-11-01, 131 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 60 | 144.0 | 65.9 | 5.9 | 2.3 |
| story | 62 | 149.5 | 57.6 | 7.0 | 1.8 |

**Verdict: classic wins** (median views classic 144.0 vs story 149.5, skip 65.9 vs 57.6). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 31 | 143 | 71.3 | 5.8 | 2.1 |
| demo | 31 | 145 | 62.9 | 6.0 | 2.3 |

Within-day (B − A), 18 days: skip -5.9 pts, views -128. B had the lower skip rate on 11 of 18 days.
Median skip difference B − A: 95% interval -11.6 to -2.4 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.3 vs B 62.9, views A 143 vs B 145). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 43 | 131 | 63.7 | 5.8 | 1.7 |
| utility | 44 | 155.0 | 60.2 | 6.7 | 2.0 |
| hobby | 44 | 153.0 | 57.8 | 6.8 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 35 | 148 | 59 | 6.1 | 2.7 |
| evening | 44 | 136.0 | 63.6 | 6.0 | 1.7 |
| night | 44 | 150.0 | 61.1 | 6.8 | 2.1 |

## Top 5 overall

- 151-celestia: 1444 views, skip 52.2%, 9.9s watch, hook price, hobby
- 089-lmms: 1420 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1353 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1256 views, skip 55.8%, 7.0s watch, hook story, hobby
- 062-mixxx: 1224 views, skip 63.2%, 10.2s watch, hook price, hobby
