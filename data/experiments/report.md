# @itsongit experiments (2026-12-29)

Reels ≥48 h old: 229 (65 baseline before 2026-11-01, 164 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 77 | 151 | 65.8 | 6.2 | 2.2 |
| story | 78 | 155.0 | 57.6 | 7.2 | 1.9 |

**Verdict: classic wins** (median views classic 151 vs story 155.0, skip 65.8 vs 57.6). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 40 | 151.0 | 70.0 | 6.4 | 2.5 |
| demo | 39 | 146 | 64.7 | 5.9 | 2.0 |

Within-day (B − A), 24 days: skip -5.1 pts, views -173. B had the lower skip rate on 15 of 24 days.
Median skip difference B − A: 95% interval -10.0 to -1.5 pts (negative = B better).
**Verdict: A (price) wins** (skip A 70.0 vs B 64.7, views A 151.0 vs B 146). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 54 | 131.5 | 65.6 | 5.9 | 1.7 |
| utility | 55 | 163 | 59.8 | 6.8 | 2.1 |
| hobby | 55 | 158 | 60.1 | 6.7 | 2.4 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 46 | 150.0 | 58.5 | 6.5 | 2.7 |
| evening | 55 | 149 | 63.5 | 6.1 | 1.9 |
| night | 55 | 156 | 63 | 6.9 | 2.1 |

## Top 5 overall

- 236-rigsofrods: 18212 views, skip 37.4%, 16.7s watch, hook story, hobby
- 151-celestia: 2178 views, skip 49.7%, 10.4s watch, hook price, hobby
- 089-lmms: 1436 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1270 views, skip 55.8%, 7.1s watch, hook story, hobby
