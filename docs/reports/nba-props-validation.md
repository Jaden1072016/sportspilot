# NBA player prop projections: held-out validation

Generated 2026-12-21T20:20:52.678Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-21T20:20:37Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 64,188 player-games, 320,940 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0970 | 0.3189 |
| Poisson (no extra spread) | 0.0971 | 0.3680 |
| SportsPilot without pace/defense | 0.0919 | 0.2949 |
| NBA-PROPS-v1.0 | 0.0917 | 0.2942 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 182577 | 0.023 | 0.028 |
| 10-20% | 35517 | 0.145 | 0.160 |
| 20-30% | 21847 | 0.247 | 0.270 |
| 30-40% | 16606 | 0.348 | 0.369 |
| 40-50% | 13222 | 0.448 | 0.465 |
| 50-60% | 11009 | 0.550 | 0.562 |
| 60-70% | 9900 | 0.649 | 0.659 |
| 70-80% | 8966 | 0.749 | 0.745 |
| 80-90% | 8621 | 0.852 | 0.837 |
| 90-100% | 12675 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 64,188 player-games, 320,940 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1035 | 0.3363 |
| Poisson (no extra spread) | 0.0990 | 0.3250 |
| SportsPilot without pace/defense | 0.0981 | 0.3130 |
| NBA-PROPS-v1.0 | 0.0980 | 0.3129 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 172834 | 0.024 | 0.028 |
| 10-20% | 36991 | 0.145 | 0.145 |
| 20-30% | 24714 | 0.248 | 0.244 |
| 30-40% | 19029 | 0.348 | 0.342 |
| 40-50% | 15486 | 0.449 | 0.437 |
| 50-60% | 13363 | 0.548 | 0.528 |
| 60-70% | 10967 | 0.649 | 0.626 |
| 70-80% | 9893 | 0.749 | 0.727 |
| 80-90% | 8512 | 0.850 | 0.820 |
| 90-100% | 9151 | 0.953 | 0.930 |

## Assists (lines 2, 4, 6, 8, 10+; 64,188 player-games, 320,940 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2974 |
| Poisson (no extra spread) | 0.0852 | 0.2765 |
| SportsPilot without pace/defense | 0.0848 | 0.2709 |
| NBA-PROPS-v1.0 | 0.0847 | 0.2707 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 188332 | 0.018 | 0.021 |
| 10-20% | 29830 | 0.146 | 0.150 |
| 20-30% | 19323 | 0.248 | 0.253 |
| 30-40% | 16080 | 0.349 | 0.355 |
| 40-50% | 14100 | 0.448 | 0.448 |
| 50-60% | 11647 | 0.549 | 0.538 |
| 60-70% | 10131 | 0.649 | 0.646 |
| 70-80% | 9328 | 0.749 | 0.739 |
| 80-90% | 9692 | 0.851 | 0.843 |
| 90-100% | 12477 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 64,188 player-games, 320,940 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1203 | 0.3817 |
| Poisson (no extra spread) | 0.1147 | 0.3637 |
| SportsPilot without pace/defense | 0.1145 | 0.3589 |
| NBA-PROPS-v1.0 | 0.1145 | 0.3589 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 153427 | 0.026 | 0.035 |
| 10-20% | 39468 | 0.146 | 0.163 |
| 20-30% | 26770 | 0.248 | 0.266 |
| 30-40% | 20877 | 0.348 | 0.358 |
| 40-50% | 17522 | 0.449 | 0.454 |
| 50-60% | 15241 | 0.549 | 0.548 |
| 60-70% | 14500 | 0.650 | 0.649 |
| 70-80% | 13967 | 0.749 | 0.732 |
| 80-90% | 12465 | 0.848 | 0.839 |
| 90-100% | 6703 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
