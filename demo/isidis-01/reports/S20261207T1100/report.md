# Lot S20261207T1100: AT-202 high

AT-202 was **-50.5 degC** (spec high -72), sampled at SP-product on 2026-12-07 11:00 UTC.

penguineer 0.5.0, run 20261226T124601Z-06f965.

## Summary

The leading hypothesis, with high confidence: the regime changed (DRY.bypass and the tags that moved with it).

- `DRY.bypass` (high): The regime changed from 2026-12-07 07:50 to 10:50 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 0.2 h before the sample; the lot was made during it or right after it. [E002]
- `TT-301` (low): TT-301 (E-301) ran 10.8 degC low from 2026-12-07 08:00, 0 min upstream of the sample point. [E003]
- `JT-001` (low): JT-001 (EL-101) ran 25 % low from 2026-12-07 08:00, 0 min upstream of the sample point. [E004]
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `DRY.bypass` | regime change | 1.00 | high | The regime changed from 2026-12-07 07:50 to 10:50 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 0.2 h before the sample; the lot was made during it or right after it. |
| 2 | `TT-301` | process | 0.10 | low | TT-301 (E-301) ran 10.8 degC low from 2026-12-07 08:00, 0 min upstream of the sample point. |
| 3 | `JT-001` | process | 0.03 | low | JT-001 (EL-101) ran 25 % low from 2026-12-07 08:00, 0 min upstream of the sample point. |

### #1 DRY.bypass

Path: DRY.bypass, dead time 0 min.


![#1 DRY.bypass shifted 0 min](evidence/01-DRY.bypass.png)

### #2 TT-301

Path: E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.16, median moved -10.8 (-2.6 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.00, r = +0.86 over 12 earlier lab results, sign does not fit the deviation

![#2 TT-301 shifted 0 min](evidence/02-TT-301.png)

### #3 JT-001

Path: EL-101 → S-H2 → S-feed → R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.05, median moved -25 (-2.2 reference scales)
- onset: not run, no quality onset
- lag correlation: 0.00, r = +0.74 over 12 earlier lab results, sign does not fit the deviation

![#3 JT-001 shifted 0 min](evidence/03-JT-001.png)

## Ruled out

- `TT-201`: follows the loop:TIC-201 setpoint change
- `FT-102`: follows the loop:FIC-102 setpoint change
- `FT-101`: follows the loop:FIC-101 setpoint change
- `TIC-201.sp`: moved with the regime change
- `FFC-102.out`: moved with the regime change
- `FIC-101.rsp`: moved with the regime change
- `TT-200`: did not move in the lot

## How this was worked out

- Lot window: 2026-12-07 08:00 to 2026-12-07 11:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 4, TIC-201.mode = 1, TIC-201.sp = 340
- Reference lots: S20261128T1700 (-74.5), S20261128T1400 (-72.5), S20261128T1100 (-72)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: the lot spans a regime change; it counts as the regime it ended in
- Note: 68 earlier lots skipped: different regime
- Note: AT-202 started to move with lot S20261128T1700, before it left spec
- Note: the regime changed from 2026-12-07 07:50 to 10:50 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 0.2 h before the sample
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
