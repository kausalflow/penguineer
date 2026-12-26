# Lot S20261215T0200: AT-201 low

AT-201 was **95.5 %** (spec low 96), sampled at SP-product on 2026-12-15 02:00 UTC.

penguineer 0.5.0, run 20261226T124602Z-a7fd2b.

## Summary

The leading hypothesis, with high confidence: the regime changed (DRY.bypass and the tags that moved with it).

- `DRY.bypass` (high): The regime changed from 2026-12-14 20:00 to 23:00 (DRY.bypass 0.9 to 0.03, H2.rate 14 to 9, TIC-201.sp 435 to 395), 3.0 h before the sample; the lot was made during it or right after it. [E002]
- `TT-301` (medium): TT-301 (E-301) ran 10.3 degC high from 2026-12-14 23:00, 0 min upstream of the sample point. [E003]
- `JT-001` (medium): JT-001 (EL-101) ran 24.8 % high from 2026-12-14 23:00, 0 min upstream of the sample point. [E004]
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `DRY.bypass` | regime change | 1.00 | high | The regime changed from 2026-12-14 20:00 to 23:00 (DRY.bypass 0.9 to 0.03, H2.rate 14 to 9, TIC-201.sp 435 to 395), 3.0 h before the sample; the lot was made during it or right after it. |
| 2 | `TT-301` | process | 0.37 | medium | TT-301 (E-301) ran 10.3 degC high from 2026-12-14 23:00, 0 min upstream of the sample point. |
| 3 | `JT-001` | process | 0.30 | medium | JT-001 (EL-101) ran 24.8 % high from 2026-12-14 23:00, 0 min upstream of the sample point. |
| 4 | `D-401` | unmeasured disturbance | 0.20 | low | no measured tag upstream moved enough to explain AT-201; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes) |

### #1 DRY.bypass

Path: DRY.bypass, dead time 0 min.


![#1 DRY.bypass shifted 0 min](evidence/01-DRY.bypass.png)

### #2 TT-301

Path: E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.05, median moved 10.3 (+2.2 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.89, r = -0.89 over 12 earlier lab results

![#2 TT-301 shifted 0 min](evidence/02-TT-301.png)

### #3 JT-001

Path: EL-101 → S-H2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.01, median moved 24.8 (+2.0 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.78, r = -0.78 over 12 earlier lab results

![#3 JT-001 shifted 0 min](evidence/03-JT-001.png)

### #4 D-401

Path: D-401 → S-product, dead time 0 min.


## Ruled out

- `TT-201`: moved with the regime change
- `FT-102`: moved with the regime change
- `FT-101`: moved with the regime change
- `TT-200`: did not move in the lot

## How this was worked out

- Lot window: 2026-12-14 23:00 to 2026-12-15 02:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0.03, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 9, TIC-201.mode = 1, TIC-201.sp = 395
- Reference lots: S20261201T1100 (96.1), S20261201T0800 (96.7), S20261201T0500 (96.7)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: 104 earlier lots skipped: different regime
- Note: AT-201 started to move with lot S20261201T1400, before it left spec
- Note: the regime changed from 2026-12-14 20:00 to 23:00 (DRY.bypass 0.9 to 0.03, H2.rate 14 to 9, TIC-201.sp 435 to 395), 3.0 h before the sample
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
