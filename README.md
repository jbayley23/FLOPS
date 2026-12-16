# FLOPS Calculator

**https://jbayley23.github.io/FLOPS/ FLOPS (Frontier League OPS Equivalent)** estimates what a player's OPS from another league might look like in the Frontier League.

## How to use

1. Select the player's league.
2. Enter the player's OPS (for example, `0.900`).
3. Click **Calculate FLOPS**.

You'll see the FLOPS value, how it compares to the Frontier League average, a tier rating and a step-by-step breakdown.

## How it works

1. **Regression to the mean:** `Adjusted OPS = (Player OPS × 0.8) + (League OPS × 0.2)`
2. **OPS index:** `OPS Index = Adjusted OPS ÷ League OPS`
3. **League translation:** `Translated Index = OPS Index × League Factor`
4. **Conversion:** `FLOPS = Translated Index × 0.750`

The Frontier League average OPS used is **0.750**.

| League | League OPS | Translation factor |
|---|---|---|
| D1 Mid Major | 0.775 | 0.82 |
| D1 Power 5 | 0.740 | 0.92 |
| NAIA | 0.810 | 0.66 |
| D2 NCAA | 0.800 | 0.78 |
| AA | 0.720 | 1.24 |

## Tiers

| FLOPS | Tier |
|---|---|
| 0.900 and up | Elite |
| 0.800 to under 0.900 | Above Average |
| 0.720 to under 0.800 | Average |
| 0.650 to under 0.720 | Below Average |
| Under 0.650 | Replacement Level |

## Running it locally

Open `index.html` in any web browser. There's nothing to install.

## Limitations

These are estimates based on league averages and translation factors. Actual performance may vary because of park effects, sample size and player development. The calculator applies the same 20% regression to every player, however many plate appearances they have.
