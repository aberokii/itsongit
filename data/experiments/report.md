# @itsongit experiments (2026-12-12)

Reels ≥48 h old: 178 (65 baseline before 2026-11-01, 113 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 51 | 141 | 66.7 | 6.0 | 2.3 |
| story | 53 | 153 | 57.5 | 7.1 | 2.0 |

**Verdict: classic wins** (median views classic 141 vs story 153, skip 66.7 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 27 | 141 | 71.1 | 5.8 | 2.5 |
| demo | 26 | 141.5 | 63.0 | 6.3 | 2.3 |

Within-day (B − A), 15 days: skip -5.0 pts, views -100. B had the lower skip rate on 8 of 15 days.
Median skip difference B − A: 95% interval -14.0 to -1.0 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.1 vs B 63.0, views A 141 vs B 141.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 37 | 132 | 62.5 | 5.9 | 1.7 |
| utility | 38 | 153.0 | 60.7 | 6.7 | 2.1 |
| hobby | 38 | 166.0 | 57.5 | 7.0 | 2.4 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 29 | 148 | 58.5 | 5.8 | 2.9 |
| evening | 38 | 145.5 | 63.0 | 6.3 | 1.9 |
| night | 38 | 152.0 | 60.7 | 6.8 | 2.1 |

## Top 5 overall

- 089-lmms: 1410 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1333 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1204 views, skip 63%, 10.2s watch, hook price, hobby
- 182-nam: 1048 views, skip 57.9%, 8.0s watch, hook story, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
