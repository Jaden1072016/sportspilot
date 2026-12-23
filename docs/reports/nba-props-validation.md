# NBA player prop projections: held-out validation

Generated 2026-12-23T17:59:06.360Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-23T17:58:55Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 64,461 player-games, 322,305 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0970 | 0.3188 |
| Poisson (no extra spread) | 0.0971 | 0.3679 |
| SportsPilot without pace/defense | 0.0919 | 0.2948 |
| NBA-PROPS-v1.0 | 0.0917 | 0.2941 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 183386 | 0.023 | 0.028 |
| 10-20% | 35659 | 0.145 | 0.160 |
| 20-30% | 21951 | 0.247 | 0.270 |
| 30-40% | 16666 | 0.348 | 0.369 |
| 40-50% | 13273 | 0.448 | 0.465 |
| 50-60% | 11057 | 0.550 | 0.562 |
| 60-70% | 9936 | 0.649 | 0.659 |
| 70-80% | 9006 | 0.749 | 0.745 |
| 80-90% | 8654 | 0.852 | 0.837 |
| 90-100% | 12717 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 64,461 player-games, 322,305 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1035 | 0.3362 |
| Poisson (no extra spread) | 0.0990 | 0.3250 |
| SportsPilot without pace/defense | 0.0980 | 0.3129 |
| NBA-PROPS-v1.0 | 0.0980 | 0.3128 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 173608 | 0.024 | 0.028 |
| 10-20% | 37150 | 0.145 | 0.145 |
| 20-30% | 24809 | 0.248 | 0.244 |
| 30-40% | 19104 | 0.348 | 0.342 |
| 40-50% | 15554 | 0.449 | 0.437 |
| 50-60% | 13406 | 0.548 | 0.528 |
| 60-70% | 11015 | 0.649 | 0.626 |
| 70-80% | 9926 | 0.749 | 0.728 |
| 80-90% | 8547 | 0.850 | 0.820 |
| 90-100% | 9186 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 64,461 player-games, 322,305 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2973 |
| Poisson (no extra spread) | 0.0852 | 0.2764 |
| SportsPilot without pace/defense | 0.0848 | 0.2708 |
| NBA-PROPS-v1.0 | 0.0847 | 0.2707 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 189163 | 0.018 | 0.021 |
| 10-20% | 29945 | 0.146 | 0.150 |
| 20-30% | 19407 | 0.248 | 0.253 |
| 30-40% | 16146 | 0.349 | 0.355 |
| 40-50% | 14164 | 0.448 | 0.449 |
| 50-60% | 11686 | 0.549 | 0.538 |
| 60-70% | 10184 | 0.649 | 0.647 |
| 70-80% | 9357 | 0.749 | 0.739 |
| 80-90% | 9730 | 0.851 | 0.843 |
| 90-100% | 12523 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 64,461 player-games, 322,305 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1203 | 0.3816 |
| Poisson (no extra spread) | 0.1147 | 0.3636 |
| SportsPilot without pace/defense | 0.1144 | 0.3588 |
| NBA-PROPS-v1.0 | 0.1144 | 0.3588 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 154104 | 0.026 | 0.035 |
| 10-20% | 39640 | 0.146 | 0.163 |
| 20-30% | 26867 | 0.248 | 0.266 |
| 30-40% | 20973 | 0.348 | 0.358 |
| 40-50% | 17593 | 0.449 | 0.454 |
| 50-60% | 15303 | 0.549 | 0.548 |
| 60-70% | 14561 | 0.650 | 0.649 |
| 70-80% | 14020 | 0.749 | 0.733 |
| 80-90% | 12517 | 0.848 | 0.840 |
| 90-100% | 6727 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
