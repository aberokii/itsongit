# @itsongit experiments (2027-01-02)

Reels ≥48 h old: 241 (65 baseline before 2026-11-01, 176 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 83 | 155 | 65.8 | 6.3 | 2.2 |
| story | 84 | 152.5 | 58.0 | 7.0 | 1.9 |

**Verdict: classic wins** (median views classic 155 vs story 152.5, skip 65.8 vs 58.0). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 43 | 151 | 69.4 | 6.5 | 2.5 |
| demo | 42 | 154.0 | 64.0 | 6.2 | 2.0 |

Within-day (B − A), 26 days: skip -6.5 pts, views -162. B had the lower skip rate on 17 of 26 days.
Median skip difference B − A: 95% interval -11.6 to -1.2 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 69.4 vs B 64.0, views A 151 vs B 154.0). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 58 | 132.0 | 66.4 | 6.0 | 1.7 |
| utility | 59 | 163 | 60.7 | 6.8 | 2.1 |
| hobby | 59 | 179 | 58.3 | 6.9 | 2.4 |

**Verdict: hobby leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 50 | 151.0 | 58.5 | 6.7 | 2.5 |
| evening | 59 | 149 | 64.3 | 6.1 | 2.0 |
| night | 59 | 158 | 63 | 6.8 | 2.0 |

## Top 5 overall

- 236-rigsofrods: 18930 views, skip 37.7%, 16.6s watch, hook story, hobby
- 151-celestia: 2423 views, skip 49.1%, 10.5s watch, hook price, hobby
- 089-lmms: 1440 views, skip 49%, 9.3s watch, hook story, hobby
- 110-scrcpy: 1355 views, skip 51.5%, 9.7s watch, hook story, utility
- 238-opendaw: 1314 views, skip 53.3%, 7.0s watch, hook story, hobby
