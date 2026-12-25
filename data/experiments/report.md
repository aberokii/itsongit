# @itsongit experiments (2026-12-25)

Reels ≥48 h old: 217 (65 baseline before 2026-11-01, 152 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 71 | 146 | 66.1 | 6.2 | 2.3 |
| story | 72 | 152.0 | 57.6 | 7.2 | 2.0 |

**Verdict: classic wins** (median views classic 146 vs story 152.0, skip 66.1 vs 57.6). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 37 | 149 | 69.4 | 6.3 | 2.6 |
| demo | 36 | 145.5 | 64.1 | 6.0 | 2.2 |

Within-day (B − A), 22 days: skip -5.0 pts, views -162. B had the lower skip rate on 14 of 22 days.
Median skip difference B − A: 95% interval -10.0 to -1.5 pts (negative = B better).
**Verdict: A (price) wins** (skip A 69.4 vs B 64.1, views A 149 vs B 145.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 50 | 131.5 | 65.3 | 5.8 | 1.9 |
| utility | 51 | 162 | 59.8 | 6.7 | 2.1 |
| hobby | 51 | 155 | 58.3 | 6.7 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 42 | 148.0 | 58.5 | 6.5 | 2.7 |
| evening | 51 | 145 | 63.2 | 6.1 | 1.9 |
| night | 51 | 155 | 61.6 | 6.9 | 2.1 |

## Top 5 overall

- 151-celestia: 1817 views, skip 51%, 10.0s watch, hook price, hobby
- 089-lmms: 1431 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1265 views, skip 55.8%, 7.1s watch, hook story, hobby
- 062-mixxx: 1250 views, skip 63.2%, 10.3s watch, hook price, hobby
