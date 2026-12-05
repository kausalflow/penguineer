# Lot S20261101T1700: AT-201 low

AT-201 was **80.5 %** (spec low 81), sampled at SP-product on 2026-11-01 17:00 UTC.

penguineer 0.5.0, run 20261205T152707Z-e443e5.

## Summary

The leading hypothesis, with high confidence: TT-200 moved low.

- `TT-200` (high): TT-200 (S-feed) ran 9.43 degC low from 2026-11-01 14:00, 0 min upstream of the sample point. [E003, E002]
- `TT-301` (medium): TT-301 (E-301) ran 13.9 degC high from 2026-11-01 14:00, 0 min upstream of the sample point. [E004]
- `JT-001` (medium): JT-001 (EL-101) ran 24.8 % high from 2026-11-01 14:00, 0 min upstream of the sample point. [E005]
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `TT-200` | process | 0.62 | high | TT-200 (S-feed) ran 9.43 degC low from 2026-11-01 14:00, 0 min upstream of the sample point. |
| 2 | `TT-301` | process | 0.44 | medium | TT-301 (E-301) ran 13.9 degC high from 2026-11-01 14:00, 0 min upstream of the sample point. |
| 3 | `JT-001` | process | 0.36 | medium | JT-001 (EL-101) ran 24.8 % high from 2026-11-01 14:00, 0 min upstream of the sample point. |

### #1 TT-200

Path: S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 1.00, median moved -9.43 (-6.8 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.00, r = -0.06 over 6 earlier lab results, sign does not fit the deviation

![#1 TT-200 shifted 0 min](evidence/01-TT-200.png)
- E002: loop:TIC-201 absorbed a disturbance: TT-201 held, output moved -5.36

### #2 TT-301

Path: E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.11, median moved 13.9 (+2.4 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.98, r = -0.98 over 6 earlier lab results

![#2 TT-301 shifted 0 min](evidence/02-TT-301.png)

### #3 JT-001

Path: EL-101 → S-H2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.01, median moved 24.8 (+2.0 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.95, r = -0.95 over 6 earlier lab results

![#3 JT-001 shifted 0 min](evidence/03-JT-001.png)

## Ruled out

- `TT-201`: held at setpoint by loop:TIC-201 while its output moved -5.36 (-3.1 reference scales)
- `FT-102`: did not move in the lot
- `FT-101`: did not move in the lot

## How this was worked out

- Lot window: 2026-11-01 14:00 to 2026-11-01 17:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0.9, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 14, TIC-201.mode = 1, TIC-201.sp = 435
- Reference lots: S20261101T0800 (84.3), S20261101T0500 (84.6), S20261101T0200 (83.1)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
