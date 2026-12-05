# NBA player prop projections: held-out validation

Generated 2026-12-05T19:24:52.648Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-05T19:24:37Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 62,098 player-games, 310,490 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0972 | 0.3193 |
| Poisson (no extra spread) | 0.0972 | 0.3691 |
| SportsPilot without pace/defense | 0.0921 | 0.2955 |
| NBA-PROPS-v1.0 | 0.0919 | 0.2947 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 176556 | 0.023 | 0.028 |
| 10-20% | 34371 | 0.145 | 0.160 |
| 20-30% | 21103 | 0.247 | 0.270 |
| 30-40% | 16108 | 0.348 | 0.368 |
| 40-50% | 12767 | 0.448 | 0.465 |
| 50-60% | 10682 | 0.550 | 0.563 |
| 60-70% | 9573 | 0.649 | 0.660 |
| 70-80% | 8661 | 0.749 | 0.745 |
| 80-90% | 8364 | 0.852 | 0.837 |
| 90-100% | 12305 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 62,098 player-games, 310,490 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1038 | 0.3370 |
| Poisson (no extra spread) | 0.0993 | 0.3261 |
| SportsPilot without pace/defense | 0.0983 | 0.3139 |
| NBA-PROPS-v1.0 | 0.0983 | 0.3138 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 167076 | 0.024 | 0.028 |
| 10-20% | 35781 | 0.145 | 0.145 |
| 20-30% | 23928 | 0.248 | 0.244 |
| 30-40% | 18422 | 0.348 | 0.342 |
| 40-50% | 15029 | 0.449 | 0.437 |
| 50-60% | 12923 | 0.548 | 0.528 |
| 60-70% | 10593 | 0.649 | 0.627 |
| 70-80% | 9631 | 0.749 | 0.727 |
| 80-90% | 8245 | 0.850 | 0.819 |
| 90-100% | 8862 | 0.953 | 0.930 |

## Assists (lines 2, 4, 6, 8, 10+; 62,098 player-games, 310,490 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2975 |
| Poisson (no extra spread) | 0.0853 | 0.2768 |
| SportsPilot without pace/defense | 0.0848 | 0.2711 |
| NBA-PROPS-v1.0 | 0.0848 | 0.2710 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 182225 | 0.018 | 0.021 |
| 10-20% | 28890 | 0.146 | 0.150 |
| 20-30% | 18669 | 0.248 | 0.253 |
| 30-40% | 15499 | 0.349 | 0.355 |
| 40-50% | 13699 | 0.448 | 0.448 |
| 50-60% | 11243 | 0.549 | 0.537 |
| 60-70% | 9756 | 0.650 | 0.647 |
| 70-80% | 9042 | 0.749 | 0.738 |
| 80-90% | 9368 | 0.851 | 0.843 |
| 90-100% | 12099 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 62,098 player-games, 310,490 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1204 | 0.3820 |
| Poisson (no extra spread) | 0.1149 | 0.3642 |
| SportsPilot without pace/defense | 0.1146 | 0.3593 |
| NBA-PROPS-v1.0 | 0.1146 | 0.3592 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 148447 | 0.026 | 0.035 |
| 10-20% | 38148 | 0.146 | 0.163 |
| 20-30% | 25931 | 0.248 | 0.266 |
| 30-40% | 20168 | 0.348 | 0.358 |
| 40-50% | 16944 | 0.449 | 0.454 |
| 50-60% | 14753 | 0.549 | 0.547 |
| 60-70% | 14022 | 0.650 | 0.649 |
| 70-80% | 13516 | 0.749 | 0.732 |
| 80-90% | 12064 | 0.848 | 0.838 |
| 90-100% | 6497 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
