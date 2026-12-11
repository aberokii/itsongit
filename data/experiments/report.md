# @itsongit experiments (2026-12-11)

Reels ≥48 h old: 175 (65 baseline before 2026-11-01, 110 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 50 | 142.0 | 67.1 | 6.2 | 2.4 |
| story | 51 | 153 | 57.5 | 6.8 | 1.8 |

**Verdict: classic wins** (median views classic 142.0 vs story 153, skip 67.1 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 26 | 144.0 | 71.2 | 5.7 | 2.7 |
| demo | 26 | 141.5 | 63.4 | 6.3 | 2.3 |

Within-day (B − A), 15 days: skip -4.8 pts, views -96. B had the lower skip rate on 8 of 15 days.
Median skip difference B − A: 95% interval -14.2 to -1.1 pts (negative = B better).
**Verdict: A (price) wins** (skip A 71.2 vs B 63.4, views A 144.0 vs B 141.5). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 36 | 132.0 | 61.8 | 6.1 | 1.8 |
| utility | 37 | 153 | 60 | 6.7 | 2.1 |
| hobby | 37 | 156 | 57.5 | 6.9 | 2.3 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 28 | 148.0 | 58.7 | 5.8 | 3.0 |
| evening | 37 | 146 | 62.8 | 6.4 | 2.0 |
| night | 37 | 155 | 60.6 | 6.8 | 2.0 |

## Top 5 overall

- 089-lmms: 1407 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1331 views, skip 51.2%, 9.8s watch, hook story, utility
- 062-mixxx: 1195 views, skip 63%, 10.2s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 933 views, skip 42.6%, 11.2s watch, hook price, hobby
