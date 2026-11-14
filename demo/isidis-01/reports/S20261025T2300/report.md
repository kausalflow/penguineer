# Lot S20261025T2300: AT-201 low

AT-201 was **94.2 %** (spec low 99.5), sampled at SP-product on 2026-10-25 23:00 UTC.

penguineer 0.5.0, run 20261114T132000Z-31e175.

## Summary

The leading hypothesis, with high confidence: the regime changed (DRY.bypass and the tags that moved with it).

- `DRY.bypass` (high): The regime changed from 2026-10-25 17:40 to 20:40 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 2.3 h before the sample; the lot was made during it or right after it. [E002]
- `D-401` (low): no measured tag upstream moved enough to explain AT-201; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes)
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `DRY.bypass` | regime change | 1.00 | high | The regime changed from 2026-10-25 17:40 to 20:40 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 2.3 h before the sample; the lot was made during it or right after it. |
| 2 | `D-401` | unmeasured disturbance | 0.20 | low | no measured tag upstream moved enough to explain AT-201; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes) |

### #1 DRY.bypass

Path: DRY.bypass, dead time 0 min.


![#1 DRY.bypass shifted 0 min](evidence/01-DRY.bypass.png)

### #2 D-401

Path: D-401 → S-product, dead time 0 min.


## Ruled out

- `TT-201`: moved with the regime change
- `FT-102`: moved with the regime change
- `FT-101`: moved with the regime change
- `TT-301`: did not move in the lot
- `TT-200`: did not move in the lot
- `JT-001`: did not move in the lot

## How this was worked out

- Lot window: 2026-10-25 20:00 to 2026-10-25 23:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 4, TIC-201.mode = 1, TIC-201.sp = 340
- Reference lots: S20261013T1100 (99.6), S20261013T0800 (99.6), S20261013T0500 (99.6)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: the lot spans a regime change; it counts as the regime it ended in
- Note: 98 earlier lots skipped: different regime
- Note: AT-201 started to move with lot S20261013T1100, before it left spec
- Note: the regime changed from 2026-10-25 17:40 to 20:40 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 2.3 h before the sample
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
