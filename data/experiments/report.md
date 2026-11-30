# @itsongit experiments (2026-11-30)

Reels ≥48 h old: 142 (65 baseline before 2026-11-01, 77 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 33 | 143 | 68.6 | 5.6 | 2.1 |
| story | 35 | 158 | 58.3 | 6.7 | 2.0 |

**Verdict: classic wins** (median views classic 143 vs story 158, skip 68.6 vs 58.3). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 18 | 148.0 | 71.2 | 5.6 | 2.1 |
| demo | 17 | 130 | 66.7 | 5.9 | 1.4 |

Within-day (B − A), 9 days: skip -2.6 pts, views -124. B had the lower skip rate on 4 of 9 days.
Median skip difference B − A: 95% interval -13.8 to +1.9 pts (negative = B better).
**Verdict: A (price) wins** (skip A 71.2 vs B 66.7, views A 148.0 vs B 130). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 25 | 132 | 66.7 | 5.5 | 1.5 |
| utility | 26 | 174.0 | 60.2 | 6.7 | 2.1 |
| hobby | 26 | 152.0 | 60.4 | 6.3 | 2.0 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 17 | 150 | 59.5 | 5.7 | 2.9 |
| evening | 26 | 143.5 | 65.8 | 6.0 | 1.7 |
| night | 26 | 152.0 | 62.5 | 6.5 | 1.8 |

## Top 5 overall

- 089-lmms: 1391 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1322 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1144 views, skip 63.6%, 10.2s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 908 views, skip 42.7%, 11.0s watch, hook price, hobby
