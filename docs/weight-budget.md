# Weight and space budget

Spreadsheet: [weight_budget_v2.xlsx](weight_budget_v2.xlsx)

## Purpose
Decide how much ballast the submarine needs, where it goes, and whether everything fits inside the hull tube, before buying parts.

## Method
- Buoyancy = water density x displaced volume (tube + the part of the end caps sticking out of the tube).
- Sealed items count their full mass. Free-flooding items (fairings, thrusters, hardware, hose clamps) count their apparent weight: m x (1 - water density / material density).
- Ballast mass is calculated so that net buoyancy equals the target (+75 g) and its position x is calculated so that the longitudinal centre of gravity is at x = 0 (no trim).
- Checks: ballast inside the usable length, stability arm BG >= 20 mm, free internal volume >= 25 %.
- Masses of parts not yet bought are estimates; replace them with weighed values when the parts arrive.

## Sheets
- `Parameters`: water density, tube and cap dimensions, targets.
- `Budget`: item list, moments, calculated ballast and results with checks.
- `Change log`: what changed in each version and why.

## Change log
| Version | Date | Change | Source |
|---|---|---|---|
| v0 | 2026-11-22 | First budget with estimated masses and positions. | Step 6 |
| v0 | 2026-11-23 | Positions of battery, boards and ballast from the Fusion packaging study. | Step 7 |
| v1 | 2026-11-25 | Cap flange 120 -> 108 mm (protruding cap volume 181 -> 147 cm3); cap mass 120 -> 115 g. | Step 9 |
| v1 | 2026-11-25 | Fairings: 123 g each at +-340 mm (from the Fusion model, PETG assumed). | Step 9-10 |
| v1 | 2026-11-25 | Two stainless hose clamps added (30 g each, estimate). | Step 10 |
| v2 | 2026-12-04 | Fairings rebuilt with a longer nose: 116.7 cm3, 148 g each; centre of mass at +-354 mm is an estimate. | Step 10 redo |
| v2 | 2026-12-04 | Thruster layout from Fusion (2 vertical at mid-length, 2 horizontal aft); mass 60 -> 200 g each (pump housing 250-260 g). | Step 11 |

## Results
| Version | Ballast | BG | Free internal volume |
|---|---|---|---|
| v0 | 3,836 g | 26.0 mm | 81 % |
| v1 | 3,771 g | 25.7 mm | 81 % |
| v2 | 3,511 g | 24.6 mm | 82 % |

All checks pass in the three versions.

## Open items
- Replace the estimated fairing centre of mass with the value read from Fusion.
- Replace estimated masses with weighed values after purchase (thrusters, clamps, cells).
- Revisit the target length: the model is now about 935 mm tip to tip.
