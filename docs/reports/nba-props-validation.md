# NBA player prop projections: held-out validation

Generated 2026-12-28T21:36:11.689Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-28T21:35:55Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 65,333 player-games, 326,665 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0969 | 0.3186 |
| Poisson (no extra spread) | 0.0970 | 0.3676 |
| SportsPilot without pace/defense | 0.0918 | 0.2946 |
| NBA-PROPS-v1.0 | 0.0916 | 0.2939 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 186014 | 0.023 | 0.028 |
| 10-20% | 36126 | 0.145 | 0.160 |
| 20-30% | 22233 | 0.247 | 0.270 |
| 30-40% | 16875 | 0.348 | 0.369 |
| 40-50% | 13429 | 0.448 | 0.465 |
| 50-60% | 11216 | 0.550 | 0.562 |
| 60-70% | 10047 | 0.649 | 0.660 |
| 70-80% | 9114 | 0.749 | 0.744 |
| 80-90% | 8762 | 0.852 | 0.837 |
| 90-100% | 12849 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 65,333 player-games, 326,665 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1034 | 0.3359 |
| Poisson (no extra spread) | 0.0988 | 0.3245 |
| SportsPilot without pace/defense | 0.0979 | 0.3125 |
| NBA-PROPS-v1.0 | 0.0978 | 0.3124 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 176091 | 0.024 | 0.028 |
| 10-20% | 37652 | 0.145 | 0.145 |
| 20-30% | 25137 | 0.248 | 0.244 |
| 30-40% | 19349 | 0.348 | 0.342 |
| 40-50% | 15724 | 0.449 | 0.436 |
| 50-60% | 13594 | 0.548 | 0.527 |
| 60-70% | 11150 | 0.649 | 0.627 |
| 70-80% | 10023 | 0.749 | 0.728 |
| 80-90% | 8650 | 0.850 | 0.821 |
| 90-100% | 9295 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 65,333 player-games, 326,665 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0898 | 0.2970 |
| Poisson (no extra spread) | 0.0851 | 0.2761 |
| SportsPilot without pace/defense | 0.0847 | 0.2705 |
| NBA-PROPS-v1.0 | 0.0846 | 0.2704 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 191789 | 0.018 | 0.021 |
| 10-20% | 30355 | 0.146 | 0.150 |
| 20-30% | 19659 | 0.248 | 0.252 |
| 30-40% | 16328 | 0.349 | 0.355 |
| 40-50% | 14379 | 0.448 | 0.449 |
| 50-60% | 11832 | 0.549 | 0.538 |
| 60-70% | 10323 | 0.649 | 0.648 |
| 70-80% | 9474 | 0.749 | 0.739 |
| 80-90% | 9856 | 0.851 | 0.843 |
| 90-100% | 12670 | 0.955 | 0.947 |

## Threes (lines 1, 2, 3, 4, 5+; 65,333 player-games, 326,665 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1202 | 0.3815 |
| Poisson (no extra spread) | 0.1147 | 0.3636 |
| SportsPilot without pace/defense | 0.1144 | 0.3588 |
| NBA-PROPS-v1.0 | 0.1144 | 0.3587 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 156236 | 0.026 | 0.035 |
| 10-20% | 40182 | 0.146 | 0.163 |
| 20-30% | 27209 | 0.248 | 0.266 |
| 30-40% | 21257 | 0.348 | 0.358 |
| 40-50% | 17822 | 0.449 | 0.453 |
| 50-60% | 15516 | 0.549 | 0.548 |
| 60-70% | 14765 | 0.650 | 0.649 |
| 70-80% | 14180 | 0.749 | 0.733 |
| 80-90% | 12685 | 0.848 | 0.840 |
| 90-100% | 6813 | 0.934 | 0.914 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
