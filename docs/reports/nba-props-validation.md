# NBA player prop projections: held-out validation

Generated 2026-12-01T00:10:29.300Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-01T00:10:15Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 61,467 player-games, 307,335 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0972 | 0.3192 |
| Poisson (no extra spread) | 0.0972 | 0.3688 |
| SportsPilot without pace/defense | 0.0921 | 0.2954 |
| NBA-PROPS-v1.0 | 0.0918 | 0.2946 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 174765 | 0.023 | 0.028 |
| 10-20% | 34009 | 0.145 | 0.161 |
| 20-30% | 20875 | 0.247 | 0.270 |
| 30-40% | 15942 | 0.348 | 0.368 |
| 40-50% | 12649 | 0.448 | 0.465 |
| 50-60% | 10571 | 0.550 | 0.564 |
| 60-70% | 9476 | 0.649 | 0.659 |
| 70-80% | 8567 | 0.749 | 0.744 |
| 80-90% | 8291 | 0.852 | 0.836 |
| 90-100% | 12190 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 61,467 player-games, 307,335 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1037 | 0.3368 |
| Poisson (no extra spread) | 0.0992 | 0.3260 |
| SportsPilot without pace/defense | 0.0983 | 0.3138 |
| NBA-PROPS-v1.0 | 0.0982 | 0.3136 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 165374 | 0.024 | 0.028 |
| 10-20% | 35403 | 0.145 | 0.145 |
| 20-30% | 23695 | 0.248 | 0.244 |
| 30-40% | 18213 | 0.348 | 0.342 |
| 40-50% | 14898 | 0.449 | 0.437 |
| 50-60% | 12789 | 0.548 | 0.528 |
| 60-70% | 10478 | 0.649 | 0.627 |
| 70-80% | 9545 | 0.749 | 0.727 |
| 80-90% | 8171 | 0.850 | 0.819 |
| 90-100% | 8769 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 61,467 player-games, 307,335 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2975 |
| Poisson (no extra spread) | 0.0852 | 0.2768 |
| SportsPilot without pace/defense | 0.0848 | 0.2711 |
| NBA-PROPS-v1.0 | 0.0848 | 0.2710 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 180401 | 0.018 | 0.021 |
| 10-20% | 28593 | 0.146 | 0.150 |
| 20-30% | 18475 | 0.248 | 0.253 |
| 30-40% | 15327 | 0.349 | 0.355 |
| 40-50% | 13574 | 0.448 | 0.449 |
| 50-60% | 11120 | 0.549 | 0.537 |
| 60-70% | 9650 | 0.650 | 0.647 |
| 70-80% | 8945 | 0.749 | 0.737 |
| 80-90% | 9273 | 0.851 | 0.843 |
| 90-100% | 11977 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 61,467 player-games, 307,335 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1204 | 0.3820 |
| Poisson (no extra spread) | 0.1149 | 0.3641 |
| SportsPilot without pace/defense | 0.1146 | 0.3593 |
| NBA-PROPS-v1.0 | 0.1146 | 0.3592 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 146969 | 0.026 | 0.035 |
| 10-20% | 37740 | 0.146 | 0.164 |
| 20-30% | 25674 | 0.248 | 0.266 |
| 30-40% | 19952 | 0.348 | 0.358 |
| 40-50% | 16765 | 0.449 | 0.454 |
| 50-60% | 14606 | 0.549 | 0.547 |
| 60-70% | 13868 | 0.650 | 0.649 |
| 70-80% | 13371 | 0.749 | 0.732 |
| 80-90% | 11946 | 0.848 | 0.837 |
| 90-100% | 6444 | 0.934 | 0.913 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
