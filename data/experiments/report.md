# @itsongit experiments (2026-12-21)

Reels ≥48 h old: 205 (65 baseline before 2026-11-01, 140 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 65 | 146 | 65.8 | 6.1 | 2.3 |
| story | 66 | 150.5 | 57.6 | 7.0 | 1.9 |

**Verdict: classic wins** (median views classic 146 vs story 150.5, skip 65.8 vs 57.6). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 34 | 146.0 | 70.4 | 6.1 | 2.4 |
| demo | 33 | 146 | 62.5 | 6.1 | 2.2 |

Within-day (B − A), 20 days: skip -6.6 pts, views -121. B had the lower skip rate on 13 of 20 days.
Median skip difference B − A: 95% interval -11.9 to -2.1 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 70.4 vs B 62.5, views A 146.0 vs B 146). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 46 | 131.5 | 65.1 | 5.8 | 1.8 |
| utility | 47 | 157 | 59.8 | 6.7 | 2.0 |
| hobby | 47 | 158 | 57.8 | 6.6 | 2.3 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 38 | 148.0 | 58.8 | 6.3 | 2.7 |
| evening | 47 | 137 | 63.7 | 6.1 | 1.7 |
| night | 47 | 153 | 61.4 | 6.8 | 2.1 |

## Top 5 overall

- 151-celestia: 1574 views, skip 51.9%, 9.9s watch, hook price, hobby
- 089-lmms: 1426 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1354 views, skip 51.4%, 9.7s watch, hook story, utility
- 196-playnite: 1259 views, skip 55.8%, 7.0s watch, hook story, hobby
- 062-mixxx: 1239 views, skip 63.1%, 10.2s watch, hook price, hobby
