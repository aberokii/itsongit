# @itsongit experiments (2026-12-08)

Reels ≥48 h old: 166 (65 baseline before 2026-11-01, 101 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 45 | 145 | 66.4 | 5.9 | 2.3 |
| story | 47 | 150 | 57.5 | 6.7 | 1.8 |

**Verdict: classic wins** (median views classic 145 vs story 150, skip 66.4 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 24 | 143.5 | 71.5 | 5.6 | 2.6 |
| demo | 23 | 145 | 63.1 | 6.0 | 1.9 |

Within-day (B − A), 13 days: skip -5.2 pts, views -99. B had the lower skip rate on 8 of 13 days.
Median skip difference B − A: 95% interval -15.4 to -2.4 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.5 vs B 63.1, views A 143.5 vs B 145). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 33 | 132 | 62.5 | 5.8 | 1.7 |
| utility | 34 | 160.0 | 60.0 | 6.7 | 1.9 |
| hobby | 34 | 152.0 | 58.0 | 6.8 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 25 | 142 | 58.5 | 5.7 | 2.7 |
| evening | 34 | 147.0 | 63.0 | 6.2 | 1.8 |
| night | 34 | 155.5 | 60.6 | 6.8 | 2.0 |

## Top 5 overall

- 089-lmms: 1405 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1327 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1180 views, skip 63%, 10.3s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 923 views, skip 42.6%, 11.1s watch, hook price, hobby
