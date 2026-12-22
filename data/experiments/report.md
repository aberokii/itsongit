# @itsongit experiments (2026-12-22)

Reels ≥48 h old: 208 (65 baseline before 2026-11-01, 143 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 66 | 148.0 | 65.9 | 6.1 | 2.3 |
| story | 68 | 151.5 | 57.6 | 7.2 | 2.0 |

**Verdict: classic wins** (median views classic 148.0 vs story 151.5, skip 65.9 vs 57.6). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 34 | 146.0 | 70.2 | 6.1 | 2.4 |
| demo | 34 | 148.0 | 63.0 | 6.2 | 2.2 |

Within-day (B − A), 20 days: skip -6.4 pts, views -124. B had the lower skip rate on 13 of 20 days.
Median skip difference B − A: 95% interval -11.2 to -1.9 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 70.2 vs B 63.0, views A 146.0 vs B 148.0). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 47 | 131 | 65.2 | 5.9 | 1.9 |
| utility | 48 | 158.0 | 60.2 | 6.7 | 2.0 |
| hobby | 48 | 168.0 | 58.0 | 6.7 | 2.3 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 39 | 148 | 58.5 | 6.5 | 2.7 |
| evening | 48 | 141.0 | 64.0 | 6.0 | 1.8 |
| night | 48 | 154.5 | 61.3 | 6.8 | 2.1 |

## Top 5 overall

- 151-celestia: 1634 views, skip 51.6%, 9.9s watch, hook price, hobby
- 089-lmms: 1427 views, skip 48.9%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 196-playnite: 1264 views, skip 55.7%, 7.1s watch, hook story, hobby
- 062-mixxx: 1242 views, skip 63.1%, 10.2s watch, hook price, hobby
