# @itsongit experiments (2026-12-06)

Reels ≥48 h old: 160 (65 baseline before 2026-11-01, 95 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 42 | 145.0 | 67.4 | 6.0 | 2.1 |
| story | 44 | 149.0 | 58.1 | 6.7 | 1.8 |

**Verdict: classic wins** (median views classic 145.0 vs story 149.0, skip 67.4 vs 58.1). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 22 | 142.5 | 71.5 | 5.6 | 2.1 |
| demo | 22 | 145.0 | 63.8 | 6.2 | 1.9 |

Within-day (B − A), 12 days: skip -4.3 pts, views -98. B had the lower skip rate on 7 of 12 days.
Median skip difference B − A: 95% interval -14.6 to -1.8 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.5 vs B 63.8, views A 142.5 vs B 145.0). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 31 | 132 | 62.5 | 5.8 | 1.5 |
| utility | 32 | 160.0 | 60.5 | 6.6 | 2.0 |
| hobby | 32 | 152.0 | 58.5 | 6.8 | 2.2 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 23 | 148 | 58.5 | 5.7 | 2.7 |
| evening | 32 | 145.0 | 63.0 | 6.1 | 1.7 |
| night | 32 | 155.5 | 61.9 | 6.8 | 1.8 |

## Top 5 overall

- 089-lmms: 1404 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1325 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1175 views, skip 63.1%, 10.3s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 917 views, skip 42.9%, 11.0s watch, hook price, hobby
