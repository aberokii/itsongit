# @itsongit experiments (2026-12-07)

Reels ≥48 h old: 163 (65 baseline before 2026-11-01, 98 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 44 | 141.5 | 67.2 | 5.8 | 2.2 |
| story | 45 | 150 | 57.5 | 6.7 | 1.8 |

**Verdict: classic wins** (median views classic 141.5 vs story 150, skip 67.2 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 23 | 138 | 71.8 | 5.6 | 2.1 |
| demo | 23 | 145 | 63.6 | 6.0 | 1.9 |

Within-day (B − A), 13 days: skip -5.3 pts, views -95. B had the lower skip rate on 8 of 13 days.
Median skip difference B − A: 95% interval -15.7 to -3.2 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.8 vs B 63.6, views A 138 vs B 145). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 32 | 132.0 | 63.9 | 5.7 | 1.6 |
| utility | 33 | 164 | 60.3 | 6.7 | 2.0 |
| hobby | 33 | 149 | 57.6 | 6.7 | 2.2 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 24 | 145.0 | 59.2 | 5.7 | 2.8 |
| evening | 33 | 146 | 62.8 | 6.1 | 1.7 |
| night | 33 | 155 | 61 | 6.7 | 1.8 |

## Top 5 overall

- 089-lmms: 1404 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1325 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1180 views, skip 63%, 10.3s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 920 views, skip 42.7%, 11.1s watch, hook price, hobby
