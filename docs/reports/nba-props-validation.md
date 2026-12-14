# NBA player prop projections: held-out validation

Generated 2026-12-14T02:34:05.905Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-14T02:33:48Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 62,906 player-games, 314,530 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0971 | 0.3190 |
| Poisson (no extra spread) | 0.0972 | 0.3686 |
| SportsPilot without pace/defense | 0.0920 | 0.2952 |
| NBA-PROPS-v1.0 | 0.0918 | 0.2945 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 178873 | 0.023 | 0.028 |
| 10-20% | 34815 | 0.145 | 0.160 |
| 20-30% | 21379 | 0.247 | 0.269 |
| 30-40% | 16320 | 0.348 | 0.368 |
| 40-50% | 12936 | 0.448 | 0.465 |
| 50-60% | 10803 | 0.550 | 0.562 |
| 60-70% | 9708 | 0.649 | 0.660 |
| 70-80% | 8781 | 0.749 | 0.743 |
| 80-90% | 8462 | 0.852 | 0.837 |
| 90-100% | 12453 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 62,906 player-games, 314,530 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1037 | 0.3367 |
| Poisson (no extra spread) | 0.0992 | 0.3256 |
| SportsPilot without pace/defense | 0.0982 | 0.3136 |
| NBA-PROPS-v1.0 | 0.0982 | 0.3134 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 169274 | 0.024 | 0.028 |
| 10-20% | 36245 | 0.145 | 0.145 |
| 20-30% | 24245 | 0.248 | 0.244 |
| 30-40% | 18657 | 0.348 | 0.342 |
| 40-50% | 15210 | 0.449 | 0.437 |
| 50-60% | 13095 | 0.548 | 0.528 |
| 60-70% | 10739 | 0.649 | 0.626 |
| 70-80% | 9735 | 0.749 | 0.727 |
| 80-90% | 8354 | 0.850 | 0.819 |
| 90-100% | 8976 | 0.953 | 0.930 |

## Assists (lines 2, 4, 6, 8, 10+; 62,906 player-games, 314,530 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2975 |
| Poisson (no extra spread) | 0.0852 | 0.2767 |
| SportsPilot without pace/defense | 0.0848 | 0.2710 |
| NBA-PROPS-v1.0 | 0.0848 | 0.2709 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 184551 | 0.018 | 0.021 |
| 10-20% | 29275 | 0.146 | 0.150 |
| 20-30% | 18922 | 0.248 | 0.253 |
| 30-40% | 15721 | 0.349 | 0.354 |
| 40-50% | 13857 | 0.448 | 0.448 |
| 50-60% | 11391 | 0.549 | 0.538 |
| 60-70% | 9903 | 0.650 | 0.646 |
| 70-80% | 9158 | 0.749 | 0.738 |
| 80-90% | 9497 | 0.851 | 0.842 |
| 90-100% | 12255 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 62,906 player-games, 314,530 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1203 | 0.3818 |
| Poisson (no extra spread) | 0.1148 | 0.3640 |
| SportsPilot without pace/defense | 0.1146 | 0.3591 |
| NBA-PROPS-v1.0 | 0.1145 | 0.3590 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 150369 | 0.026 | 0.035 |
| 10-20% | 38675 | 0.146 | 0.163 |
| 20-30% | 26233 | 0.248 | 0.266 |
| 30-40% | 20460 | 0.348 | 0.358 |
| 40-50% | 17160 | 0.449 | 0.453 |
| 50-60% | 14934 | 0.549 | 0.547 |
| 60-70% | 14208 | 0.650 | 0.649 |
| 70-80% | 13701 | 0.749 | 0.732 |
| 80-90% | 12212 | 0.848 | 0.839 |
| 90-100% | 6578 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
