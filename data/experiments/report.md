# @itsongit experiments (2026-12-09)

Reels ≥48 h old: 169 (65 baseline before 2026-11-01, 104 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 47 | 145 | 65.4 | 6.0 | 2.3 |
| story | 48 | 149.5 | 57.9 | 6.8 | 1.8 |

**Verdict: classic wins** (median views classic 145 vs story 149.5, skip 65.4 vs 57.9). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 25 | 139 | 71.3 | 5.6 | 2.4 |
| demo | 24 | 145.5 | 62.8 | 6.2 | 2.1 |

Within-day (B − A), 14 days: skip -5.2 pts, views -92. B had the lower skip rate on 8 of 14 days.
Median skip difference B − A: 95% interval -15.4 to -1.5 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.3 vs B 62.8, views A 139 vs B 145.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 34 | 132.0 | 61.8 | 5.8 | 1.7 |
| utility | 35 | 156 | 60 | 6.7 | 2.0 |
| hobby | 35 | 155 | 57.6 | 6.7 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 26 | 145.0 | 58.4 | 5.8 | 2.8 |
| evening | 35 | 146 | 62.8 | 6.3 | 1.9 |
| night | 35 | 155 | 60.3 | 6.8 | 2.0 |

## Top 5 overall

- 089-lmms: 1407 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1327 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1187 views, skip 63%, 10.3s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 930 views, skip 42.8%, 11.1s watch, hook price, hobby
