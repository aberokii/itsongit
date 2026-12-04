# @itsongit experiments (2026-12-04)

Reels ≥48 h old: 154 (65 baseline before 2026-11-01, 89 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 39 | 145 | 68.1 | 5.9 | 2.1 |
| story | 41 | 150 | 58.1 | 6.3 | 1.7 |

**Verdict: classic wins** (median views classic 145 vs story 150, skip 68.1 vs 58.1). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 21 | 148 | 71.3 | 5.6 | 2.1 |
| demo | 20 | 144.5 | 64.5 | 6.2 | 1.9 |

Within-day (B − A), 11 days: skip -3.4 pts, views -100. B had the lower skip rate on 6 of 11 days.
Median skip difference B − A: 95% interval -14.1 to +0.1 pts (negative = B better).
**Verdict: A (price) wins** (skip A 71.3 vs B 64.5, views A 148 vs B 144.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 29 | 132 | 62.5 | 5.6 | 1.4 |
| utility | 30 | 166.5 | 60.2 | 6.6 | 2.1 |
| hobby | 30 | 156.5 | 58.8 | 6.6 | 2.0 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 21 | 148 | 58.3 | 5.8 | 2.7 |
| evening | 30 | 144.5 | 63.4 | 6.0 | 1.5 |
| night | 30 | 155.0 | 61.0 | 6.7 | 1.8 |

## Top 5 overall

- 089-lmms: 1396 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1324 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1161 views, skip 63.3%, 10.3s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 910 views, skip 42.8%, 11.0s watch, hook price, hobby
