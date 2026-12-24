# NBA player prop projections: held-out validation

Generated 2026-12-24T17:50:26.894Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-24T17:50:15Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 64,796 player-games, 323,980 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0970 | 0.3188 |
| Poisson (no extra spread) | 0.0971 | 0.3679 |
| SportsPilot without pace/defense | 0.0919 | 0.2948 |
| NBA-PROPS-v1.0 | 0.0917 | 0.2941 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 184402 | 0.023 | 0.028 |
| 10-20% | 35834 | 0.145 | 0.160 |
| 20-30% | 22050 | 0.247 | 0.270 |
| 30-40% | 16756 | 0.348 | 0.369 |
| 40-50% | 13333 | 0.448 | 0.465 |
| 50-60% | 11110 | 0.550 | 0.562 |
| 60-70% | 9978 | 0.649 | 0.659 |
| 70-80% | 9050 | 0.749 | 0.745 |
| 80-90% | 8696 | 0.852 | 0.836 |
| 90-100% | 12771 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 64,796 player-games, 323,980 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1035 | 0.3361 |
| Poisson (no extra spread) | 0.0989 | 0.3248 |
| SportsPilot without pace/defense | 0.0980 | 0.3128 |
| NBA-PROPS-v1.0 | 0.0979 | 0.3126 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 174556 | 0.024 | 0.028 |
| 10-20% | 37346 | 0.145 | 0.145 |
| 20-30% | 24939 | 0.248 | 0.244 |
| 30-40% | 19193 | 0.348 | 0.342 |
| 40-50% | 15618 | 0.449 | 0.437 |
| 50-60% | 13485 | 0.548 | 0.527 |
| 60-70% | 11061 | 0.649 | 0.626 |
| 70-80% | 9969 | 0.749 | 0.728 |
| 80-90% | 8584 | 0.850 | 0.820 |
| 90-100% | 9229 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 64,796 player-games, 323,980 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0898 | 0.2972 |
| Poisson (no extra spread) | 0.0851 | 0.2763 |
| SportsPilot without pace/defense | 0.0847 | 0.2707 |
| NBA-PROPS-v1.0 | 0.0847 | 0.2705 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 190170 | 0.018 | 0.021 |
| 10-20% | 30099 | 0.146 | 0.150 |
| 20-30% | 19505 | 0.248 | 0.252 |
| 30-40% | 16223 | 0.349 | 0.355 |
| 40-50% | 14240 | 0.448 | 0.449 |
| 50-60% | 11744 | 0.549 | 0.538 |
| 60-70% | 10243 | 0.649 | 0.647 |
| 70-80% | 9399 | 0.749 | 0.739 |
| 80-90% | 9777 | 0.851 | 0.843 |
| 90-100% | 12580 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 64,796 player-games, 323,980 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1203 | 0.3816 |
| Poisson (no extra spread) | 0.1147 | 0.3636 |
| SportsPilot without pace/defense | 0.1144 | 0.3588 |
| NBA-PROPS-v1.0 | 0.1144 | 0.3588 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 154925 | 0.026 | 0.035 |
| 10-20% | 39853 | 0.146 | 0.163 |
| 20-30% | 26990 | 0.248 | 0.266 |
| 30-40% | 21092 | 0.348 | 0.358 |
| 40-50% | 17674 | 0.449 | 0.453 |
| 50-60% | 15384 | 0.549 | 0.548 |
| 60-70% | 14641 | 0.650 | 0.650 |
| 70-80% | 14077 | 0.749 | 0.733 |
| 80-90% | 12584 | 0.848 | 0.840 |
| 90-100% | 6760 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
