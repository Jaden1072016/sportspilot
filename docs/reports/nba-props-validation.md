# NBA player prop projections: held-out validation

Generated 2026-12-20T16:14:49.732Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-20T16:14:34Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 63,985 player-games, 319,925 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0970 | 0.3189 |
| Poisson (no extra spread) | 0.0971 | 0.3681 |
| SportsPilot without pace/defense | 0.0919 | 0.2949 |
| NBA-PROPS-v1.0 | 0.0917 | 0.2942 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 182006 | 0.023 | 0.028 |
| 10-20% | 35411 | 0.145 | 0.160 |
| 20-30% | 21766 | 0.247 | 0.270 |
| 30-40% | 16556 | 0.348 | 0.369 |
| 40-50% | 13178 | 0.448 | 0.465 |
| 50-60% | 10970 | 0.550 | 0.562 |
| 60-70% | 9871 | 0.649 | 0.659 |
| 70-80% | 8936 | 0.749 | 0.745 |
| 80-90% | 8592 | 0.852 | 0.836 |
| 90-100% | 12639 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 63,985 player-games, 319,925 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1035 | 0.3363 |
| Poisson (no extra spread) | 0.0990 | 0.3251 |
| SportsPilot without pace/defense | 0.0981 | 0.3131 |
| NBA-PROPS-v1.0 | 0.0980 | 0.3129 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 172267 | 0.024 | 0.028 |
| 10-20% | 36872 | 0.145 | 0.145 |
| 20-30% | 24641 | 0.248 | 0.244 |
| 30-40% | 18972 | 0.348 | 0.342 |
| 40-50% | 15445 | 0.449 | 0.437 |
| 50-60% | 13318 | 0.548 | 0.528 |
| 60-70% | 10930 | 0.649 | 0.626 |
| 70-80% | 9873 | 0.749 | 0.727 |
| 80-90% | 8483 | 0.850 | 0.820 |
| 90-100% | 9124 | 0.953 | 0.930 |

## Assists (lines 2, 4, 6, 8, 10+; 63,985 player-games, 319,925 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2974 |
| Poisson (no extra spread) | 0.0852 | 0.2765 |
| SportsPilot without pace/defense | 0.0848 | 0.2709 |
| NBA-PROPS-v1.0 | 0.0847 | 0.2707 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 187742 | 0.018 | 0.021 |
| 10-20% | 29734 | 0.146 | 0.150 |
| 20-30% | 19265 | 0.248 | 0.253 |
| 30-40% | 16023 | 0.349 | 0.355 |
| 40-50% | 14055 | 0.448 | 0.449 |
| 50-60% | 11605 | 0.549 | 0.538 |
| 60-70% | 10098 | 0.649 | 0.646 |
| 70-80% | 9302 | 0.749 | 0.739 |
| 80-90% | 9657 | 0.851 | 0.843 |
| 90-100% | 12444 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 63,985 player-games, 319,925 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1203 | 0.3817 |
| Poisson (no extra spread) | 0.1147 | 0.3637 |
| SportsPilot without pace/defense | 0.1145 | 0.3589 |
| NBA-PROPS-v1.0 | 0.1145 | 0.3588 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 152963 | 0.026 | 0.035 |
| 10-20% | 39338 | 0.146 | 0.163 |
| 20-30% | 26681 | 0.248 | 0.266 |
| 30-40% | 20809 | 0.348 | 0.358 |
| 40-50% | 17467 | 0.449 | 0.453 |
| 50-60% | 15186 | 0.549 | 0.548 |
| 60-70% | 14450 | 0.650 | 0.649 |
| 70-80% | 13929 | 0.749 | 0.732 |
| 80-90% | 12416 | 0.848 | 0.839 |
| 90-100% | 6686 | 0.934 | 0.914 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
