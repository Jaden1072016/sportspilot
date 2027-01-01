# NBA player prop projections: held-out validation

Generated 2027-01-01T18:56:32.804Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2027-01-01T18:56:15Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 65,955 player-games, 329,775 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0968 | 0.3183 |
| Poisson (no extra spread) | 0.0969 | 0.3672 |
| SportsPilot without pace/defense | 0.0918 | 0.2943 |
| NBA-PROPS-v1.0 | 0.0915 | 0.2936 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 187905 | 0.023 | 0.028 |
| 10-20% | 36455 | 0.145 | 0.160 |
| 20-30% | 22434 | 0.247 | 0.270 |
| 30-40% | 17020 | 0.348 | 0.369 |
| 40-50% | 13532 | 0.448 | 0.465 |
| 50-60% | 11335 | 0.550 | 0.563 |
| 60-70% | 10121 | 0.649 | 0.660 |
| 70-80% | 9180 | 0.749 | 0.744 |
| 80-90% | 8846 | 0.852 | 0.837 |
| 90-100% | 12947 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 65,955 player-games, 329,775 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1033 | 0.3355 |
| Poisson (no extra spread) | 0.0987 | 0.3240 |
| SportsPilot without pace/defense | 0.0978 | 0.3121 |
| NBA-PROPS-v1.0 | 0.0977 | 0.3120 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 177855 | 0.024 | 0.028 |
| 10-20% | 38029 | 0.145 | 0.145 |
| 20-30% | 25354 | 0.248 | 0.243 |
| 30-40% | 19522 | 0.348 | 0.342 |
| 40-50% | 15862 | 0.448 | 0.436 |
| 50-60% | 13711 | 0.548 | 0.528 |
| 60-70% | 11256 | 0.649 | 0.627 |
| 70-80% | 10092 | 0.749 | 0.728 |
| 80-90% | 8721 | 0.850 | 0.822 |
| 90-100% | 9373 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 65,955 player-games, 329,775 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0897 | 0.2969 |
| Poisson (no extra spread) | 0.0850 | 0.2759 |
| SportsPilot without pace/defense | 0.0846 | 0.2704 |
| NBA-PROPS-v1.0 | 0.0846 | 0.2702 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 193675 | 0.018 | 0.021 |
| 10-20% | 30664 | 0.146 | 0.150 |
| 20-30% | 19827 | 0.248 | 0.252 |
| 30-40% | 16487 | 0.349 | 0.355 |
| 40-50% | 14492 | 0.448 | 0.450 |
| 50-60% | 11935 | 0.549 | 0.538 |
| 60-70% | 10430 | 0.650 | 0.648 |
| 70-80% | 9558 | 0.749 | 0.739 |
| 80-90% | 9939 | 0.851 | 0.844 |
| 90-100% | 12768 | 0.955 | 0.947 |

## Threes (lines 1, 2, 3, 4, 5+; 65,955 player-games, 329,775 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1202 | 0.3814 |
| Poisson (no extra spread) | 0.1146 | 0.3635 |
| SportsPilot without pace/defense | 0.1144 | 0.3587 |
| NBA-PROPS-v1.0 | 0.1143 | 0.3586 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 157798 | 0.026 | 0.035 |
| 10-20% | 40542 | 0.146 | 0.163 |
| 20-30% | 27489 | 0.248 | 0.267 |
| 30-40% | 21427 | 0.348 | 0.358 |
| 40-50% | 18002 | 0.449 | 0.453 |
| 50-60% | 15656 | 0.549 | 0.548 |
| 60-70% | 14895 | 0.650 | 0.649 |
| 70-80% | 14295 | 0.749 | 0.733 |
| 80-90% | 12797 | 0.848 | 0.840 |
| 90-100% | 6874 | 0.934 | 0.914 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
