# @itsongit experiments (2026-12-13)

Reels ≥48 h old: 181 (65 baseline before 2026-11-01, 116 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 53 | 145 | 66.1 | 6.0 | 2.4 |
| story | 54 | 155.5 | 57.6 | 6.9 | 1.9 |

**Verdict: classic wins** (median views classic 145 vs story 155.5, skip 66.1 vs 57.6). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 28 | 145.5 | 71.2 | 5.8 | 2.7 |
| demo | 27 | 145 | 63.1 | 6.3 | 2.3 |

Within-day (B − A), 16 days: skip -5.4 pts, views -100. B had the lower skip rate on 10 of 16 days.
Median skip difference B − A: 95% interval -14.4 to -1.8 pts (negative = B better).
**Verdict: A (price) wins** (skip A 71.2 vs B 63.1, views A 145.5 vs B 145). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 38 | 132.0 | 63.0 | 5.8 | 1.8 |
| utility | 39 | 155 | 60.6 | 6.7 | 2.1 |
| hobby | 39 | 158 | 57.6 | 6.9 | 2.4 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 30 | 148.0 | 58.6 | 5.8 | 3.0 |
| evening | 39 | 146 | 63.2 | 6.3 | 1.9 |
| night | 39 | 149 | 60.6 | 6.8 | 2.1 |

## Top 5 overall

- 089-lmms: 1415 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1341 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1207 views, skip 63.2%, 10.2s watch, hook price, hobby
- 182-nam: 1050 views, skip 57.7%, 8.0s watch, hook story, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
