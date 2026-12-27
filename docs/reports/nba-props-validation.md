# NBA player prop projections: held-out validation

Generated 2026-12-27T17:27:32.114Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-27T17:27:19Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 65,074 player-games, 325,370 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0970 | 0.3187 |
| Poisson (no extra spread) | 0.0970 | 0.3677 |
| SportsPilot without pace/defense | 0.0919 | 0.2947 |
| NBA-PROPS-v1.0 | 0.0916 | 0.2940 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 185223 | 0.023 | 0.028 |
| 10-20% | 35989 | 0.145 | 0.160 |
| 20-30% | 22151 | 0.247 | 0.270 |
| 30-40% | 16813 | 0.348 | 0.369 |
| 40-50% | 13387 | 0.448 | 0.465 |
| 50-60% | 11168 | 0.550 | 0.562 |
| 60-70% | 10010 | 0.649 | 0.659 |
| 70-80% | 9083 | 0.749 | 0.744 |
| 80-90% | 8732 | 0.852 | 0.837 |
| 90-100% | 12814 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 65,074 player-games, 325,370 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1034 | 0.3360 |
| Poisson (no extra spread) | 0.0989 | 0.3246 |
| SportsPilot without pace/defense | 0.0979 | 0.3127 |
| NBA-PROPS-v1.0 | 0.0979 | 0.3125 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 175321 | 0.024 | 0.028 |
| 10-20% | 37514 | 0.145 | 0.145 |
| 20-30% | 25048 | 0.248 | 0.244 |
| 30-40% | 19274 | 0.348 | 0.342 |
| 40-50% | 15679 | 0.449 | 0.437 |
| 50-60% | 13540 | 0.548 | 0.527 |
| 60-70% | 11114 | 0.649 | 0.626 |
| 70-80% | 9998 | 0.749 | 0.728 |
| 80-90% | 8619 | 0.850 | 0.821 |
| 90-100% | 9263 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 65,074 player-games, 325,370 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0898 | 0.2971 |
| Poisson (no extra spread) | 0.0851 | 0.2761 |
| SportsPilot without pace/defense | 0.0847 | 0.2706 |
| NBA-PROPS-v1.0 | 0.0846 | 0.2704 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 190998 | 0.018 | 0.021 |
| 10-20% | 30237 | 0.146 | 0.150 |
| 20-30% | 19582 | 0.248 | 0.252 |
| 30-40% | 16281 | 0.349 | 0.355 |
| 40-50% | 14305 | 0.448 | 0.449 |
| 50-60% | 11798 | 0.549 | 0.538 |
| 60-70% | 10284 | 0.649 | 0.648 |
| 70-80% | 9438 | 0.749 | 0.739 |
| 80-90% | 9820 | 0.851 | 0.843 |
| 90-100% | 12627 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 65,074 player-games, 325,370 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1202 | 0.3814 |
| Poisson (no extra spread) | 0.1146 | 0.3634 |
| SportsPilot without pace/defense | 0.1144 | 0.3586 |
| NBA-PROPS-v1.0 | 0.1143 | 0.3586 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 155596 | 0.026 | 0.035 |
| 10-20% | 40019 | 0.146 | 0.163 |
| 20-30% | 27110 | 0.248 | 0.266 |
| 30-40% | 21177 | 0.348 | 0.358 |
| 40-50% | 17747 | 0.449 | 0.453 |
| 50-60% | 15461 | 0.549 | 0.548 |
| 60-70% | 14704 | 0.650 | 0.649 |
| 70-80% | 14127 | 0.749 | 0.733 |
| 80-90% | 12644 | 0.848 | 0.840 |
| 90-100% | 6785 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
