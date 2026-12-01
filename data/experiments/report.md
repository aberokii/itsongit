# @itsongit experiments (2026-12-01)

Reels ≥48 h old: 145 (65 baseline before 2026-11-01, 80 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 35 | 145 | 68.1 | 5.8 | 2.0 |
| story | 36 | 154.5 | 58.2 | 6.5 | 1.9 |

**Verdict: classic wins** (median views classic 145 vs story 154.5, skip 68.1 vs 58.2). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 19 | 149 | 71.1 | 5.6 | 2.1 |
| demo | 18 | 137.0 | 65.9 | 5.9 | 1.6 |

Within-day (B − A), 10 days: skip -3.0 pts, views -117. B had the lower skip rate on 5 of 10 days.
Median skip difference B − A: 95% interval -13.8 to +2.5 pts (negative = B better).
**Verdict: A (price) wins** (skip A 71.1 vs B 65.9, views A 149 vs B 137.0). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 26 | 133.0 | 66.7 | 5.6 | 1.6 |
| utility | 27 | 170 | 59.8 | 6.7 | 2.1 |
| hobby | 27 | 155 | 60.3 | 6.2 | 2.0 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 18 | 151.5 | 58.9 | 5.8 | 2.8 |
| evening | 27 | 144 | 64.9 | 5.9 | 1.5 |
| night | 27 | 155 | 61.4 | 6.7 | 1.8 |

## Top 5 overall

- 089-lmms: 1394 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1322 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1150 views, skip 63.4%, 10.3s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 908 views, skip 42.7%, 11.0s watch, hook price, hobby
