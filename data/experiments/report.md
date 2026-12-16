# @itsongit experiments (2026-12-16)

Reels ≥48 h old: 190 (65 baseline before 2026-11-01, 125 in the test).

## Format test: Does the animated story format (Kit the cat, beats, whip pans) beat the classic ad template?

| format | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| classic | 57 | 143 | 66.1 | 5.9 | 2.3 |
| story | 59 | 154 | 57.5 | 7.0 | 1.7 |

**Verdict: classic wins** (median views classic 143 vs story 154, skip 66.1 vs 57.5). story wins if its median views beat classic by 30%+ with no worse skip rate: then it becomes 2 of 3 daily reels (and 3 of 3 if it wins again over the next 12). Classic wins if story isn't ahead after 12 each.

## Hook test: Does showing the app in action on frame 0 cut the 3-second skip rate?

| hook | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| price | 30 | 143.0 | 71.2 | 5.8 | 2.4 |
| demo | 29 | 145 | 63.4 | 6.0 | 2.3 |

Within-day (B − A), 17 days: skip -4.9 pts, views -128. B had the lower skip rate on 10 of 17 days.
Median skip difference B − A: 95% interval -13.3 to -1.6 pts (negative = B better).
**Verdict: B (demo) wins** (skip A 71.2 vs B 63.4, views A 143.0 vs B 145). Make it the default in make.py and plan.py.

## Topic test: Which kind of 'everyone pays for this' pick travels furthest?

| topic | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| subscription | 41 | 131 | 63.4 | 5.8 | 1.7 |
| utility | 42 | 158.5 | 60.2 | 6.7 | 2.0 |
| hobby | 42 | 156.5 | 57.6 | 7.0 | 2.3 |

**Verdict: utility leads.** After 10 per arm, give the best arm 2 of the 3 daily reels; keep 1 rotating so the others keep being measured.

## Posting window (test period)

| window | n | median views | median skip % | median watch s | shares+saves /100 views |
|---|---|---|---|---|---|
| midday | 33 | 148 | 58.5 | 5.8 | 2.8 |
| evening | 42 | 141.0 | 63.4 | 6.1 | 1.7 |
| night | 42 | 153.0 | 61.1 | 6.8 | 2.1 |

## Top 5 overall

- 089-lmms: 1420 views, skip 49%, 9.2s watch, hook story, hobby
- 110-scrcpy: 1349 views, skip 51.4%, 9.7s watch, hook story, utility
- 151-celestia: 1301 views, skip 52.2%, 9.9s watch, hook price, hobby
- 196-playnite: 1251 views, skip 55.7%, 7.0s watch, hook story, hobby
- 062-mixxx: 1217 views, skip 63.3%, 10.2s watch, hook price, hobby
