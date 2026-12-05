# @itsongit experiments (2026-12-05)

Reels ≥48 h old: 157 (65 baseline before 2026-11-01, 92 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 41 | 144 | 68.1 | 5.9 | 2.1 |
| story | 42 | 149.0 | 57.8 | 6.8 | 1.8 |

**Verdict: classic wins** (median views classic 144 vs story 149.0, skip 68.1 vs 57.8). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 22 | 142.5 | 71.5 | 5.6 | 2.1 |
| demo | 21 | 144 | 64 | 6.0 | 1.9 |

Within-day (B − A), 12 days: skip -4.4 pts, views -96. B had the lower skip rate on 7 of 12 days.
Median skip difference B − A: 95% interval -14.0 to -1.2 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.5 vs B 64, views A 142.5 vs B 144). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 30 | 132.0 | 63.9 | 5.7 | 1.4 |
| utility | 31 | 164 | 60.3 | 6.5 | 2.0 |
| hobby | 31 | 155 | 58.3 | 6.9 | 2.1 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 22 | 148.0 | 58.4 | 5.8 | 2.7 |
| evening | 31 | 144 | 63.2 | 6.1 | 1.5 |
| night | 31 | 155 | 61 | 6.8 | 1.7 |

## Top 5 overall

- 089-lmms: 1400 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1325 views, skip 51.3%, 9.8s watch, hook story, utility
- 062-mixxx: 1170 views, skip 63.1%, 10.3s watch, hook price, hobby
- 076-powertoys: 1011 views, skip 52.4%, 10.1s watch, hook story, utility
- 113-luanti: 912 views, skip 42.8%, 11.0s watch, hook price, hobby
