# Lot S20261027T1700: AT-202 high

AT-202 was **-71 degC** (spec high -72), sampled at SP-product on 2026-10-27 17:00 UTC.

penguineer 0.5.0, run 20261114T132002Z-0eb754.

## Summary

The leading hypothesis, with medium confidence: FT-101 moved high.

- `FT-101` (medium): FT-101 (S-H2) ran 1.24 Nm3/h high from 2026-10-27 14:00, 0 min upstream of the sample point. [E002]
- `TT-301` (medium): TT-301 (E-301) ran 12.3 degC high from 2026-10-27 14:00, 0 min upstream of the sample point. [E003]
- `JT-001` (medium): JT-001 (EL-101) ran 24.9 % high from 2026-10-27 14:00, 0 min upstream of the sample point. [E004]
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `FT-101` | process | 0.41 | medium | FT-101 (S-H2) ran 1.24 Nm3/h high from 2026-10-27 14:00, 0 min upstream of the sample point. |
| 2 | `TT-301` | process | 0.40 | medium | TT-301 (E-301) ran 12.3 degC high from 2026-10-27 14:00, 0 min upstream of the sample point. |
| 3 | `JT-001` | process | 0.35 | medium | JT-001 (EL-101) ran 24.9 % high from 2026-10-27 14:00, 0 min upstream of the sample point. |
| 4 | `D-401` | unmeasured disturbance | 0.20 | low | no measured tag upstream moved enough to explain AT-202; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes) |

### #1 FT-101

Path: S-H2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.12, median moved 1.24 (+2.5 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.88, r = +0.88 over 12 earlier lab results

![#1 FT-101 shifted 0 min](evidence/01-FT-101.png)

### #2 TT-301

Path: E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.08, median moved 12.3 (+2.3 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.93, r = +0.93 over 12 earlier lab results

![#2 TT-301 shifted 0 min](evidence/02-TT-301.png)

### #3 JT-001

Path: EL-101 → S-H2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.03, median moved 24.9 (+2.1 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.89, r = +0.89 over 12 earlier lab results

![#3 JT-001 shifted 0 min](evidence/03-JT-001.png)

### #4 D-401

Path: D-401 → S-product, dead time 0 min.


## Ruled out

- `TT-201`: did not move in the lot
- `TT-200`: did not move in the lot
- `FT-102`: did not move in the lot

## How this was worked out

- Lot window: 2026-10-27 14:00 to 2026-10-27 17:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 4, TIC-201.mode = 1, TIC-201.sp = 340
- Reference lots: S20261027T0800 (-80.5), S20261027T0500 (-78), S20261027T0200 (-80.5)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: 100 earlier lots skipped: different regime
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
