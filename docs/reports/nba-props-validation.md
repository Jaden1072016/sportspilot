# NBA player prop projections: held-out validation

Generated 2026-12-06T19:24:40.068Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-06T19:24:24Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 62,147 player-games, 310,735 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0972 | 0.3192 |
| Poisson (no extra spread) | 0.0972 | 0.3690 |
| SportsPilot without pace/defense | 0.0921 | 0.2954 |
| NBA-PROPS-v1.0 | 0.0918 | 0.2947 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 176710 | 0.023 | 0.028 |
| 10-20% | 34402 | 0.145 | 0.161 |
| 20-30% | 21117 | 0.247 | 0.269 |
| 30-40% | 16120 | 0.348 | 0.368 |
| 40-50% | 12774 | 0.448 | 0.465 |
| 50-60% | 10689 | 0.550 | 0.563 |
| 60-70% | 9583 | 0.649 | 0.660 |
| 70-80% | 8663 | 0.749 | 0.745 |
| 80-90% | 8368 | 0.852 | 0.837 |
| 90-100% | 12309 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 62,147 player-games, 310,735 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1038 | 0.3370 |
| Poisson (no extra spread) | 0.0993 | 0.3261 |
| SportsPilot without pace/defense | 0.0983 | 0.3139 |
| NBA-PROPS-v1.0 | 0.0983 | 0.3138 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 167212 | 0.024 | 0.028 |
| 10-20% | 35812 | 0.145 | 0.146 |
| 20-30% | 23948 | 0.248 | 0.244 |
| 30-40% | 18440 | 0.348 | 0.342 |
| 40-50% | 15040 | 0.449 | 0.437 |
| 50-60% | 12930 | 0.548 | 0.528 |
| 60-70% | 10598 | 0.649 | 0.627 |
| 70-80% | 9637 | 0.749 | 0.727 |
| 80-90% | 8249 | 0.850 | 0.819 |
| 90-100% | 8869 | 0.953 | 0.930 |

## Assists (lines 2, 4, 6, 8, 10+; 62,147 player-games, 310,735 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2975 |
| Poisson (no extra spread) | 0.0852 | 0.2768 |
| SportsPilot without pace/defense | 0.0848 | 0.2711 |
| NBA-PROPS-v1.0 | 0.0848 | 0.2709 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 182382 | 0.018 | 0.021 |
| 10-20% | 28915 | 0.146 | 0.150 |
| 20-30% | 18681 | 0.248 | 0.253 |
| 30-40% | 15508 | 0.349 | 0.355 |
| 40-50% | 13708 | 0.448 | 0.448 |
| 50-60% | 11251 | 0.549 | 0.538 |
| 60-70% | 9762 | 0.650 | 0.647 |
| 70-80% | 9045 | 0.749 | 0.738 |
| 80-90% | 9375 | 0.851 | 0.842 |
| 90-100% | 12108 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 62,147 player-games, 310,735 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1204 | 0.3820 |
| Poisson (no extra spread) | 0.1149 | 0.3642 |
| SportsPilot without pace/defense | 0.1146 | 0.3593 |
| NBA-PROPS-v1.0 | 0.1146 | 0.3592 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 148566 | 0.026 | 0.035 |
| 10-20% | 38182 | 0.146 | 0.164 |
| 20-30% | 25945 | 0.248 | 0.266 |
| 30-40% | 20188 | 0.348 | 0.358 |
| 40-50% | 16958 | 0.449 | 0.454 |
| 50-60% | 14764 | 0.549 | 0.547 |
| 60-70% | 14032 | 0.650 | 0.649 |
| 70-80% | 13525 | 0.749 | 0.732 |
| 80-90% | 12073 | 0.848 | 0.838 |
| 90-100% | 6502 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
