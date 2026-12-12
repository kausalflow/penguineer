# Lot S20261130T1400: AT-201 low

AT-201 was **95.9 %** (spec low 96), sampled at SP-product on 2026-11-30 14:00 UTC.

penguineer 0.5.0, run 20261212T215529Z-675182.

## Summary

The leading hypothesis, with low confidence: an unmeasured change at D-401.

- `D-401` (low): no measured tag upstream moved enough to explain AT-201; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes)
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `D-401` | unmeasured disturbance | 0.20 | low | no measured tag upstream moved enough to explain AT-201; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes) |

### #1 D-401

Path: D-401 → S-product, dead time 0 min.


## Ruled out

- `TT-301`: did not move in the lot
- `TT-201`: did not move in the lot
- `TT-200`: did not move in the lot
- `FT-102`: did not move in the lot
- `FT-101`: did not move in the lot
- `JT-001`: did not move in the lot

## How this was worked out

- Lot window: 2026-11-30 11:00 to 2026-11-30 14:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0.03, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 9, TIC-201.mode = 1, TIC-201.sp = 395
- Reference lots: S20261129T1400 (96.1), S20261129T1100 (96.1), S20261129T0800 (96.6)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: 87 earlier lots skipped: different regime
- Note: AT-201 started to move with lot S20261129T0800, before it left spec
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
