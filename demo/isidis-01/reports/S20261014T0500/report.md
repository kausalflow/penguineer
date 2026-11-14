# Lot S20261014T0500: AT-201 low

AT-201 was **95.8 %** (spec low 96), sampled at SP-product on 2026-10-14 05:00 UTC.

penguineer 0.5.0, run 20261114T132002Z-c29b5c.

## Summary

The leading hypothesis, with medium confidence: TT-301 moved high.

- `TT-301` (medium): TT-301 (E-301) ran 10.2 degC high from 2026-10-14 02:00, 0 min upstream of the sample point. [E003]
- `JT-001` (medium): JT-001 (EL-101) ran 24.9 % high from 2026-10-14 02:00, 0 min upstream of the sample point. [E004, E002]
- `FIC-101.rsp` (medium): The setpoint FIC-101.rsp (loop:FIC-101) was changed 2.25 Nm3/h high from 2026-10-14 02:00, 0 min upstream of the sample point. [E005]
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `TT-301` | process | 1.00 | medium | TT-301 (E-301) ran 10.2 degC high from 2026-10-14 02:00, 0 min upstream of the sample point. |
| 2 | `JT-001` | process | 1.00 | medium | JT-001 (EL-101) ran 24.9 % high from 2026-10-14 02:00, 0 min upstream of the sample point. |
| 3 | `FIC-101.rsp` | setpoint change | 1.00 | medium | The setpoint FIC-101.rsp (loop:FIC-101) was changed 2.25 Nm3/h high from 2026-10-14 02:00, 0 min upstream of the sample point. |
| 4 | `FFC-102.out` | setpoint change | 1.00 | medium | The setpoint FFC-102.out (loop:FIC-102) was changed 0.565 Nm3/h high from 2026-10-14 02:00, 0 min upstream of the sample point. |

### #1 TT-301

Path: E-301 → D-401 → S-product, dead time 0 min.

- effect size: 1.00, median moved 10.2 (+76.0 reference scales)
- onset: not run, no quality onset
- lag correlation: not run, not run

![#1 TT-301 shifted 0 min](evidence/01-TT-301.png)

### #2 JT-001

Path: EL-101 → S-H2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 1.00, median moved 24.9 (+167.9 reference scales)
- onset: not run, no quality onset
- lag correlation: not run, not run

![#2 JT-001 shifted 0 min](evidence/02-JT-001.png)
- E002: loop:TIC-201 absorbed a disturbance: TT-201 held, output moved -2.17

### #3 FIC-101.rsp

Path: S-H2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 1.00, median moved 2.25 (+333333333.3 reference scales)
- onset: not run, no quality onset
- lag correlation: not run, not run

![#3 FIC-101.rsp shifted 0 min](evidence/03-FIC-101.rsp.png)

### #4 FFC-102.out

Path: S-CO2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 1.00, median moved 0.565 (+18.3 reference scales)
- onset: not run, no quality onset
- lag correlation: not run, not run

![#4 FFC-102.out shifted 0 min](evidence/04-FFC-102.out.png)

## Ruled out

- `TT-201`: held at setpoint by loop:TIC-201 while its output moved -2.17 (-5.7 reference scales)
- `FT-102`: follows the loop:FIC-102 setpoint change
- `FT-101`: follows the loop:FIC-101 setpoint change
- `TT-200`: did not move in the lot

## How this was worked out

- Lot window: 2026-10-14 02:00 to 2026-10-14 05:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0.03, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 9, TIC-201.mode = 1, TIC-201.sp = 395
- Reference lots: S20261013T2000 (97.8)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: 26 earlier lots skipped: different regime
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
