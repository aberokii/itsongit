# @itsongit experiments (2026-12-10)

Reels ≥48 h old: 172 (65 baseline before 2026-11-01, 107 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 48 | 142.0 | 66.1 | 6.2 | 2.3 |
| story | 50 | 151.5 | 57.9 | 6.8 | 1.8 |

**Verdict: classic wins** (median views classic 142.0 vs story 151.5, skip 66.1 vs 57.9). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 25 | 139 | 71.3 | 5.6 | 2.6 |
| demo | 25 | 145 | 63.1 | 6.3 | 2.3 |

Within-day (B − A), 14 days: skip -5.2 pts, views -97. B had the lower skip rate on 8 of 14 days.
Median skip difference B − A: 95% interval -15.3 to -1.1 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.3 vs B 63.1, views A 139 vs B 145). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 35 | 132 | 61 | 5.9 | 1.7 |
| utility | 36 | 155.5 | 60.0 | 6.7 | 2.0 |
| hobby | 36 | 156.5 | 57.5 | 6.8 | 2.3 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 27 | 148 | 58.5 | 5.8 | 2.9 |
| evening | 36 | 145.5 | 63.0 | 6.3 | 1.9 |
| night | 36 | 155.5 | 60.3 | 6.8 | 1.9 |

## Top 5 overall

- 089-lmms: 1407 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1327 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1192 views, skip 63.1%, 10.2s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 933 views, skip 42.6%, 11.2s watch, hook price, hobby
