# Lot S20261029T1700: AT-202 high

AT-202 was **-71 degC** (spec high -72), sampled at SP-product on 2026-10-29 17:00 UTC.

penguineer 0.5.0, run 20261114T132002Z-096d73.

## Summary

The leading hypothesis, with medium confidence: TT-201 may read wrong.

- `TT-201` (medium): TT-201 may read wrong: loop:TIC-201 held it at its setpoint by moving its output -2.95, nothing measured upstream moved, and AT-202 moved, so the true value may have left the setpoint [E003, E002]
- `D-401` (low): no measured tag upstream moved enough to explain AT-202; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes)
- `TT-200` (low): TT-200 (S-feed) ran 7.28 degC low from 2026-10-29 14:00, 0 min upstream of the sample point. [E004]
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `TT-201` | measurement fault | 0.27 | medium | TT-201 may read wrong: loop:TIC-201 held it at its setpoint by moving its output -2.95, nothing measured upstream moved, and AT-202 moved, so the true value may have left the setpoint |
| 2 | `D-401` | unmeasured disturbance | 0.20 | low | no measured tag upstream moved enough to explain AT-202; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes) |
| 3 | `TT-200` | process | 0.14 | low | TT-200 (S-feed) ran 7.28 degC low from 2026-10-29 14:00, 0 min upstream of the sample point. |
| 4 | `R-201` | unmeasured disturbance | 0.05 | low | something upstream of loop:TIC-201 disturbed R-201; the loop absorbed it |

### #1 TT-201

Path: R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.39, median moved -2.95 (-3.5 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.07, r = -0.07 over 12 earlier lab results

![#1 TT-201 shifted 0 min](evidence/01-TT-201.png)
- E002: loop:TIC-201 absorbed a disturbance: TT-201 held, output moved -2.95

### #2 D-401

Path: D-401 → S-product, dead time 0 min.


### #3 TT-200

Path: S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.23, median moved -7.28 (-2.9 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.00, r = +0.23 over 12 earlier lab results, sign does not fit the deviation

![#3 TT-200 shifted 0 min](evidence/03-TT-200.png)

### #4 R-201

Path: R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- E002: loop:TIC-201 absorbed a disturbance: TT-201 held, output moved -2.95

## Ruled out

- `TT-201`: held at setpoint by loop:TIC-201 while its output moved -2.95 (-3.5 reference scales)
- `TT-301`: did not move in the lot
- `FT-102`: did not move in the lot
- `FT-101`: did not move in the lot
- `JT-001`: did not move in the lot

## How this was worked out

- Lot window: 2026-10-29 14:00 to 2026-10-29 17:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 4, TIC-201.mode = 1, TIC-201.sp = 340
- Reference lots: S20261029T0800 (-78.5), S20261029T0500 (-76.5), S20261029T0200 (-77.5)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: 29 earlier lots skipped: different regime
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
- Note: FFC-102.out, FIC-101.out, FIC-101.rsp, FT-101, FT-102, JT-001, TT-301 follow the day cycle (24.66 h): each is compared with its usual level at that time of day
