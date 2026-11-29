# NBA player prop projections: held-out validation

Generated 2026-11-29T19:26:39.785Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-11-29T19:26:22Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 61,260 player-games, 306,300 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0972 | 0.3192 |
| Poisson (no extra spread) | 0.0972 | 0.3690 |
| SportsPilot without pace/defense | 0.0921 | 0.2955 |
| NBA-PROPS-v1.0 | 0.0918 | 0.2947 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 174179 | 0.023 | 0.028 |
| 10-20% | 33889 | 0.145 | 0.160 |
| 20-30% | 20799 | 0.247 | 0.270 |
| 30-40% | 15889 | 0.348 | 0.368 |
| 40-50% | 12614 | 0.448 | 0.465 |
| 50-60% | 10525 | 0.550 | 0.564 |
| 60-70% | 9449 | 0.649 | 0.659 |
| 70-80% | 8536 | 0.749 | 0.744 |
| 80-90% | 8264 | 0.852 | 0.836 |
| 90-100% | 12156 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 61,260 player-games, 306,300 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1037 | 0.3369 |
| Poisson (no extra spread) | 0.0992 | 0.3261 |
| SportsPilot without pace/defense | 0.0983 | 0.3139 |
| NBA-PROPS-v1.0 | 0.0982 | 0.3137 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 164817 | 0.024 | 0.028 |
| 10-20% | 35275 | 0.145 | 0.145 |
| 20-30% | 23629 | 0.248 | 0.244 |
| 30-40% | 18136 | 0.348 | 0.342 |
| 40-50% | 14852 | 0.449 | 0.436 |
| 50-60% | 12753 | 0.548 | 0.528 |
| 60-70% | 10433 | 0.649 | 0.627 |
| 70-80% | 9518 | 0.749 | 0.727 |
| 80-90% | 8151 | 0.850 | 0.819 |
| 90-100% | 8736 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 61,260 player-games, 306,300 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0900 | 0.2976 |
| Poisson (no extra spread) | 0.0853 | 0.2769 |
| SportsPilot without pace/defense | 0.0848 | 0.2712 |
| NBA-PROPS-v1.0 | 0.0848 | 0.2710 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 179823 | 0.018 | 0.021 |
| 10-20% | 28479 | 0.146 | 0.150 |
| 20-30% | 18412 | 0.248 | 0.253 |
| 30-40% | 15273 | 0.349 | 0.354 |
| 40-50% | 13535 | 0.448 | 0.449 |
| 50-60% | 11072 | 0.549 | 0.536 |
| 60-70% | 9619 | 0.650 | 0.647 |
| 70-80% | 8911 | 0.749 | 0.737 |
| 80-90% | 9240 | 0.851 | 0.843 |
| 90-100% | 11936 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 61,260 player-games, 306,300 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1204 | 0.3821 |
| Poisson (no extra spread) | 0.1149 | 0.3643 |
| SportsPilot without pace/defense | 0.1146 | 0.3594 |
| NBA-PROPS-v1.0 | 0.1146 | 0.3593 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 146498 | 0.026 | 0.035 |
| 10-20% | 37615 | 0.146 | 0.164 |
| 20-30% | 25581 | 0.248 | 0.266 |
| 30-40% | 19872 | 0.348 | 0.358 |
| 40-50% | 16711 | 0.449 | 0.454 |
| 50-60% | 14558 | 0.549 | 0.547 |
| 60-70% | 13808 | 0.650 | 0.649 |
| 70-80% | 13328 | 0.749 | 0.732 |
| 80-90% | 11904 | 0.848 | 0.837 |
| 90-100% | 6425 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
