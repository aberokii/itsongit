# @itsongit experiments (2026-12-02)

Reels ≥48 h old: 148 (65 baseline before 2026-11-01, 83 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 36 | 146.5 | 67.2 | 6.0 | 2.0 |
| story | 38 | 150.5 | 58.2 | 6.2 | 1.8 |

**Verdict: classic wins** (median views classic 146.5 vs story 150.5, skip 67.2 vs 58.2). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 19 | 149 | 71.1 | 5.6 | 2.1 |
| demo | 19 | 144 | 64.8 | 6.0 | 1.9 |

Within-day (B − A), 10 days: skip -2.9 pts, views -117. B had the lower skip rate on 5 of 10 days.
Median skip difference B − A: 95% interval -15.2 to +1.9 pts (negative = B better).
**Verdict: A (price) wins** (skip A 71.1 vs B 64.8, views A 149 vs B 144). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 27 | 132 | 65.2 | 5.6 | 1.5 |
| utility | 28 | 166.5 | 59.8 | 6.6 | 2.1 |
| hobby | 28 | 156.5 | 59.3 | 6.4 | 2.0 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 19 | 150 | 58.3 | 5.8 | 2.7 |
| evening | 28 | 145.0 | 63.6 | 6.1 | 1.7 |
| night | 28 | 152.0 | 61.3 | 6.5 | 1.8 |

## Top 5 overall

- 089-lmms: 1395 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1323 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1153 views, skip 63.3%, 10.2s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 910 views, skip 42.8%, 11.0s watch, hook price, hobby
