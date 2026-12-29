# NBA player prop projections: held-out validation

Generated 2026-12-29T18:57:41.904Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-29T18:57:24Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 65,427 player-games, 327,135 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0969 | 0.3185 |
| Poisson (no extra spread) | 0.0970 | 0.3675 |
| SportsPilot without pace/defense | 0.0918 | 0.2945 |
| NBA-PROPS-v1.0 | 0.0916 | 0.2938 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 186310 | 0.023 | 0.028 |
| 10-20% | 36168 | 0.145 | 0.160 |
| 20-30% | 22268 | 0.247 | 0.270 |
| 30-40% | 16892 | 0.348 | 0.369 |
| 40-50% | 13443 | 0.448 | 0.465 |
| 50-60% | 11235 | 0.550 | 0.562 |
| 60-70% | 10060 | 0.649 | 0.660 |
| 70-80% | 9120 | 0.749 | 0.744 |
| 80-90% | 8778 | 0.852 | 0.837 |
| 90-100% | 12861 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 65,427 player-games, 327,135 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1034 | 0.3359 |
| Poisson (no extra spread) | 0.0988 | 0.3244 |
| SportsPilot without pace/defense | 0.0979 | 0.3125 |
| NBA-PROPS-v1.0 | 0.0978 | 0.3123 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 176354 | 0.024 | 0.028 |
| 10-20% | 37712 | 0.145 | 0.145 |
| 20-30% | 25174 | 0.248 | 0.244 |
| 30-40% | 19369 | 0.348 | 0.342 |
| 40-50% | 15746 | 0.449 | 0.436 |
| 50-60% | 13617 | 0.548 | 0.528 |
| 60-70% | 11164 | 0.649 | 0.627 |
| 70-80% | 10033 | 0.749 | 0.728 |
| 80-90% | 8663 | 0.850 | 0.821 |
| 90-100% | 9303 | 0.953 | 0.931 |

## Assists (lines 2, 4, 6, 8, 10+; 65,427 player-games, 327,135 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0898 | 0.2970 |
| Poisson (no extra spread) | 0.0851 | 0.2761 |
| SportsPilot without pace/defense | 0.0847 | 0.2705 |
| NBA-PROPS-v1.0 | 0.0846 | 0.2704 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 192080 | 0.018 | 0.021 |
| 10-20% | 30396 | 0.146 | 0.150 |
| 20-30% | 19686 | 0.248 | 0.252 |
| 30-40% | 16356 | 0.349 | 0.355 |
| 40-50% | 14394 | 0.448 | 0.449 |
| 50-60% | 11845 | 0.549 | 0.538 |
| 60-70% | 10340 | 0.649 | 0.649 |
| 70-80% | 9486 | 0.749 | 0.739 |
| 80-90% | 9868 | 0.851 | 0.843 |
| 90-100% | 12684 | 0.955 | 0.947 |

## Threes (lines 1, 2, 3, 4, 5+; 65,427 player-games, 327,135 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1202 | 0.3815 |
| Poisson (no extra spread) | 0.1146 | 0.3635 |
| SportsPilot without pace/defense | 0.1144 | 0.3587 |
| NBA-PROPS-v1.0 | 0.1144 | 0.3587 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 156480 | 0.026 | 0.035 |
| 10-20% | 40238 | 0.146 | 0.163 |
| 20-30% | 27248 | 0.248 | 0.266 |
| 30-40% | 21282 | 0.348 | 0.358 |
| 40-50% | 17848 | 0.449 | 0.453 |
| 50-60% | 15536 | 0.549 | 0.548 |
| 60-70% | 14783 | 0.650 | 0.649 |
| 70-80% | 14194 | 0.749 | 0.733 |
| 80-90% | 12703 | 0.848 | 0.840 |
| 90-100% | 6823 | 0.934 | 0.914 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
