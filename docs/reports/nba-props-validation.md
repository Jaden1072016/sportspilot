# NBA player prop projections: held-out validation

Generated 2026-12-30T18:34:52.673Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-30T18:34:34Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 65,628 player-games, 328,140 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0969 | 0.3184 |
| Poisson (no extra spread) | 0.0969 | 0.3673 |
| SportsPilot without pace/defense | 0.0918 | 0.2944 |
| NBA-PROPS-v1.0 | 0.0916 | 0.2937 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 186898 | 0.023 | 0.028 |
| 10-20% | 36281 | 0.145 | 0.160 |
| 20-30% | 22336 | 0.247 | 0.269 |
| 30-40% | 16943 | 0.348 | 0.369 |
| 40-50% | 13483 | 0.448 | 0.465 |
| 50-60% | 11271 | 0.550 | 0.562 |
| 60-70% | 10084 | 0.649 | 0.660 |
| 70-80% | 9143 | 0.749 | 0.744 |
| 80-90% | 8803 | 0.852 | 0.837 |
| 90-100% | 12898 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 65,628 player-games, 328,140 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1033 | 0.3357 |
| Poisson (no extra spread) | 0.0988 | 0.3242 |
| SportsPilot without pace/defense | 0.0978 | 0.3123 |
| NBA-PROPS-v1.0 | 0.0978 | 0.3122 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 176916 | 0.024 | 0.028 |
| 10-20% | 37828 | 0.145 | 0.145 |
| 20-30% | 25244 | 0.248 | 0.243 |
| 30-40% | 19428 | 0.348 | 0.342 |
| 40-50% | 15791 | 0.449 | 0.436 |
| 50-60% | 13656 | 0.548 | 0.528 |
| 60-70% | 11203 | 0.649 | 0.626 |
| 70-80% | 10055 | 0.749 | 0.728 |
| 80-90% | 8686 | 0.850 | 0.821 |
| 90-100% | 9333 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 65,628 player-games, 328,140 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0897 | 0.2970 |
| Poisson (no extra spread) | 0.0850 | 0.2760 |
| SportsPilot without pace/defense | 0.0846 | 0.2704 |
| NBA-PROPS-v1.0 | 0.0846 | 0.2703 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 192679 | 0.018 | 0.021 |
| 10-20% | 30496 | 0.146 | 0.150 |
| 20-30% | 19739 | 0.248 | 0.252 |
| 30-40% | 16405 | 0.349 | 0.355 |
| 40-50% | 14436 | 0.448 | 0.450 |
| 50-60% | 11883 | 0.549 | 0.538 |
| 60-70% | 10375 | 0.649 | 0.648 |
| 70-80% | 9514 | 0.749 | 0.739 |
| 80-90% | 9895 | 0.851 | 0.843 |
| 90-100% | 12718 | 0.955 | 0.947 |

## Threes (lines 1, 2, 3, 4, 5+; 65,628 player-games, 328,140 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1202 | 0.3816 |
| Poisson (no extra spread) | 0.1147 | 0.3636 |
| SportsPilot without pace/defense | 0.1144 | 0.3588 |
| NBA-PROPS-v1.0 | 0.1144 | 0.3588 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 156971 | 0.026 | 0.035 |
| 10-20% | 40349 | 0.146 | 0.163 |
| 20-30% | 27348 | 0.248 | 0.266 |
| 30-40% | 21333 | 0.348 | 0.358 |
| 40-50% | 17904 | 0.449 | 0.453 |
| 50-60% | 15589 | 0.549 | 0.548 |
| 60-70% | 14828 | 0.650 | 0.649 |
| 70-80% | 14236 | 0.749 | 0.733 |
| 80-90% | 12740 | 0.848 | 0.840 |
| 90-100% | 6842 | 0.934 | 0.914 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
