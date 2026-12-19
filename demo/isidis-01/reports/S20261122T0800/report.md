# Lot S20261122T0800: AT-202 high

AT-202 was **-63 degC** (spec high -72), sampled at SP-product on 2026-11-22 08:00 UTC.

penguineer 0.5.0, run 20261219T114658Z-3db804.

## Summary

The leading hypothesis, with high confidence: the regime changed (DRY.bypass and the tags that moved with it).

- `DRY.bypass` (high): The regime changed from 2026-11-22 03:30 to 06:30 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 1.5 h before the sample; the lot was made during it or right after it. [E002]
_Summary from the template._

## Hypotheses

| # | Cause | Kind | Score | Confidence | Summary |
|---|---|---|---|---|---|
| 1 | `DRY.bypass` | regime change | 1.00 | high | The regime changed from 2026-11-22 03:30 to 06:30 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 1.5 h before the sample; the lot was made during it or right after it. |

### #1 DRY.bypass

Path: DRY.bypass, dead time 0 min.


![#1 DRY.bypass shifted 0 min](evidence/01-DRY.bypass.png)

## Ruled out

- `TT-201`: follows the loop:TIC-201 setpoint change
- `TT-301`: moved with the regime change
- `TT-200`: moved with the regime change
- `FT-102`: moved with the regime change
- `FT-101`: moved with the regime change
- `JT-001`: moved with the regime change
- `TIC-201.sp`: moved with the regime change

## How this was worked out

- Lot window: 2026-11-22 05:00 to 2026-11-22 08:01 at S-product
- Quality onset: unknown
- Regime: DRY.bypass = 0, FFC-102.ratio = 0.25, FIC-101.mode = 2, FIC-102.mode = 2, H2.rate = 4, TIC-201.mode = 1, TIC-201.sp = 340
- Reference lots: S20261122T1100 (-75), S20261122T1400 (-73), S20261122T1700 (-76.5)
- Candidates tested: 6 tags on a 600 s grid
- Confidence: Confidence: high when the score is at least 0.4 and 0.025 ahead of the next hypothesis, medium from 0.25. Test weights: effect size 0.5, onset 0.3, lag correlation 0.3. Weights fitted on the homeostat train split (85 scenarios), thresholds chosen on the homeostat validation split (85 scenarios) (homeostat 0.1.0a3, bench plant 4144102c25e7).
- Note: some flows_to edges have no dead time; they count as 0 min
- Note: the lot spans a regime change; it counts as the regime it ended in
- Note: 62 earlier lots skipped: different regime
- Note: no in-spec lot of AT-202 before S20261122T0800 in the same regime: compared with the in-spec lots after it (S20261122T1100, S20261122T1400, S20261122T1700)
- Note: the regime changed from 2026-11-22 03:30 to 06:30 (DRY.bypass 0.9 to 0, H2.rate 14 to 4, TIC-201.sp 435 to 340), 1.5 h before the sample
- Note: no online analyzer on the sampled stream: onset and correlation tests skipped
- Note: FFC-102.out, FIC-101.rsp, FT-101, FT-102, JT-001, TIC-201.out, TT-301 follow the day cycle (24.66 h): each is compared with its usual level at that time of day
