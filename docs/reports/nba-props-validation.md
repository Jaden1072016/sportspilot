# NBA player prop projections: held-out validation

Generated 2026-12-17T17:16:20.229Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-17T17:16:08Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 63,601 player-games, 318,005 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0970 | 0.3188 |
| Poisson (no extra spread) | 0.0971 | 0.3681 |
| SportsPilot without pace/defense | 0.0919 | 0.2949 |
| NBA-PROPS-v1.0 | 0.0917 | 0.2942 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 180916 | 0.023 | 0.028 |
| 10-20% | 35197 | 0.145 | 0.160 |
| 20-30% | 21622 | 0.247 | 0.269 |
| 30-40% | 16464 | 0.348 | 0.369 |
| 40-50% | 13092 | 0.448 | 0.465 |
| 50-60% | 10908 | 0.550 | 0.562 |
| 60-70% | 9813 | 0.649 | 0.660 |
| 70-80% | 8874 | 0.749 | 0.744 |
| 80-90% | 8550 | 0.852 | 0.836 |
| 90-100% | 12569 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 63,601 player-games, 318,005 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1036 | 0.3363 |
| Poisson (no extra spread) | 0.0990 | 0.3252 |
| SportsPilot without pace/defense | 0.0981 | 0.3132 |
| NBA-PROPS-v1.0 | 0.0980 | 0.3130 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 171228 | 0.024 | 0.028 |
| 10-20% | 36634 | 0.145 | 0.145 |
| 20-30% | 24507 | 0.248 | 0.244 |
| 30-40% | 18850 | 0.348 | 0.342 |
| 40-50% | 15354 | 0.449 | 0.436 |
| 50-60% | 13252 | 0.548 | 0.528 |
| 60-70% | 10851 | 0.649 | 0.626 |
| 70-80% | 9827 | 0.749 | 0.727 |
| 80-90% | 8436 | 0.850 | 0.819 |
| 90-100% | 9066 | 0.953 | 0.930 |

## Assists (lines 2, 4, 6, 8, 10+; 63,601 player-games, 318,005 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2974 |
| Poisson (no extra spread) | 0.0852 | 0.2765 |
| SportsPilot without pace/defense | 0.0848 | 0.2709 |
| NBA-PROPS-v1.0 | 0.0847 | 0.2708 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 186618 | 0.018 | 0.021 |
| 10-20% | 29576 | 0.146 | 0.150 |
| 20-30% | 19139 | 0.248 | 0.253 |
| 30-40% | 15908 | 0.349 | 0.354 |
| 40-50% | 13984 | 0.448 | 0.448 |
| 50-60% | 11535 | 0.549 | 0.538 |
| 60-70% | 10021 | 0.650 | 0.646 |
| 70-80% | 9249 | 0.749 | 0.738 |
| 80-90% | 9601 | 0.851 | 0.842 |
| 90-100% | 12374 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 63,601 player-games, 318,005 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1203 | 0.3817 |
| Poisson (no extra spread) | 0.1148 | 0.3638 |
| SportsPilot without pace/defense | 0.1145 | 0.3590 |
| NBA-PROPS-v1.0 | 0.1145 | 0.3589 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 152060 | 0.026 | 0.035 |
| 10-20% | 39096 | 0.146 | 0.163 |
| 20-30% | 26527 | 0.248 | 0.266 |
| 30-40% | 20675 | 0.348 | 0.358 |
| 40-50% | 17361 | 0.449 | 0.453 |
| 50-60% | 15092 | 0.549 | 0.547 |
| 60-70% | 14360 | 0.650 | 0.649 |
| 70-80% | 13846 | 0.749 | 0.732 |
| 80-90% | 12345 | 0.848 | 0.839 |
| 90-100% | 6643 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
