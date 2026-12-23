# @itsongit experiments (2026-12-23)

Reels ≥48 h old: 211 (65 baseline before 2026-11-01, 146 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 68 | 148.0 | 65.9 | 6.1 | 2.3 |
| story | 69 | 150 | 57.5 | 7.2 | 1.9 |

**Verdict: classic wins** (median views classic 148.0 vs story 150, skip 65.9 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 35 | 149 | 69.4 | 6.2 | 2.6 |
| demo | 35 | 146 | 63.4 | 6.0 | 2.2 |

Within-day (B − A), 21 days: skip -5.3 pts, views -164. B had the lower skip rate on 13 of 21 days.
Median skip difference B − A: 95% interval -10.7 to -1.8 pts (negative = B better).
**Verdict: A (price) wins** (skip A 69.4 vs B 63.4, views A 149 vs B 146). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 48 | 131.0 | 65.3 | 5.8 | 1.8 |
| utility | 49 | 158 | 59.8 | 6.7 | 2.1 |
| hobby | 49 | 158 | 57.8 | 6.6 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 40 | 148.0 | 58.5 | 6.5 | 2.7 |
| evening | 49 | 143 | 63.5 | 6.1 | 1.7 |
| night | 49 | 155 | 61.6 | 6.8 | 2.1 |

## Top 5 overall

- 151-celestia: 1697 views, skip 51.3%, 9.9s watch, hook price, hobby
- 089-lmms: 1427 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1265 views, skip 55.8%, 7.1s watch, hook story, hobby
- 062-mixxx: 1243 views, skip 63.1%, 10.2s watch, hook price, hobby
