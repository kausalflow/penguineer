# Lot S20261025T2300: AT-201 low

AT-201 was **94.2 %** (spec low 99.5), sampled at SP-product on 2026-10-25 23:00 UTC.

penguineer 0.5.0, run 20261121T142923Z-034487.

## Summary

The leading hypothesis, with high confidence: the regime changed (DRY.bypass and the tags that moved with it).

- `DRY.bypass` (high): The regime changed from 2026-10-25 17:40 to 20:40 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 2.3 h before the sample; the lot was made during it or right after it. [E003]
- `TT-201` (medium): TT-201 may read wrong: loop:TIC-201 held it at its setpoint by moving its output 3.64, nothing measured upstream moved, and AT-201 moved, so the true value may have left the setpoint [E004, E002]
- `D-401` (low): no measured tag upstream moved enough to explain AT-201; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes)
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `DRY.bypass` | regime change | 1.00 | high | The regime changed from 2026-10-25 17:40 to 20:40 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 2.3 h before the sample; the lot was made during it or right after it. |
| 2 | `TT-201` | measurement fault | 0.25 | medium | TT-201 may read wrong: loop:TIC-201 held it at its setpoint by moving its output 3.64, nothing measured upstream moved, and AT-201 moved, so the true value may have left the setpoint |
| 3 | `D-401` | unmeasured disturbance | 0.20 | low | no measured tag upstream moved enough to explain AT-201; something unmeasured changed in D-401 or just before the sample (a catalyst, a fouled surface, a feed component nobody analyzes) |
| 4 | `R-201` | unmeasured disturbance | 0.05 | low | something upstream of loop:TIC-201 disturbed R-201; the loop absorbed it |

### #1 DRY.bypass

Path: DRY.bypass, dead time 0 min.


![#1 DRY.bypass shifted 0 min](evidence/01-DRY.bypass.png)

### #2 TT-201

Path: R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- effect size: 0.25, median moved 3.64 (+3.0 reference scales)
- onset: not run, no quality onset
- lag correlation: not run, not run

![#2 TT-201 shifted 0 min](evidence/02-TT-201.png)
- E002: loop:TIC-201 absorbed a disturbance: TT-201 held, output moved 3.64

### #3 D-401

Path: D-401 → S-product, dead time 0 min.


### #4 R-201

Path: R-201 → V-301 → E-301 → D-401 → S-product, dead time 0 min.

- E002: loop:TIC-201 absorbed a disturbance: TT-201 held, output moved 3.64

## Ruled out

- `TT-201`: held at setpoint by loop:TIC-201 while its output moved 3.64 (+3.0 reference scales)
- `TT-301`: moved with the regime change
- `TT-200`: moved with the regime change
- `FT-102`: moved with the regime change
- `FT-101`: moved with the regime change
- `JT-001`: moved with the regime change

## How this was worked out

- Lot window: 2026-10-25 20:00 to 2026-10-25 23:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 4, TIC-201.mode = 1, TIC-201.sp = 340
- Reference lots: S20261026T1700 (99.5), S20261026T2000 (99.5), S20261026T2300 (99.5)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: the lot spans a regime change; it counts as the regime it ended in
- Note: 66 earlier lots skipped: different regime
- Note: no in-spec lot of AT-201 before S20261025T2300 in the same regime: compared with the in-spec lots after it (S20261026T1700, S20261026T2000, S20261026T2300)
- Note: the regime changed from 2026-10-25 17:40 to 20:40 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 2.3 h before the sample
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
- Note: FFC-102.out, FIC-101.out, FIC-101.rsp, FT-101, FT-102, JT-001, TT-301 follow the day cycle (24.66 h): each is compared with its usual level at that time of day
