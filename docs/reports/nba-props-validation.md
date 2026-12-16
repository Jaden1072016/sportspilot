# NBA player prop projections: held-out validation

Generated 2026-12-16T20:21:48.002Z by `app/scripts/nba/train-props.mjs`. Snapshot built 2026-12-16T20:21:32Z.

**Method.** Expected minutes and per-minute rates are exponentially weighted from earlier games only, scaled by expected pace and (points only) opponent defense. Counts follow a negative binomial whose spread was fit on 2021-2024 and scored on 2025-2027 (2027 partial). Results are conditional on the player playing. Baselines: "last 10 games" hit rate (what most prop sites show) and a Poisson model with the same average (no extra spread).

Fitted spread (negative binomial size r = r0 x mean^beta; lower = wider): {"points":{"r0":0.25,"beta":1.25},"rebounds":{"r0":1.5,"beta":1.25},"assists":{"r0":3,"beta":1},"fg3m":{"r0":4,"beta":1.25}}

## Points (lines 10, 15, 20, 25, 30+; 63,305 player-games, 316,525 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0971 | 0.3190 |
| Poisson (no extra spread) | 0.0972 | 0.3685 |
| SportsPilot without pace/defense | 0.0920 | 0.2951 |
| NBA-PROPS-v1.0 | 0.0918 | 0.2944 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 180039 | 0.023 | 0.028 |
| 10-20% | 35039 | 0.145 | 0.160 |
| 20-30% | 21520 | 0.247 | 0.270 |
| 30-40% | 16404 | 0.348 | 0.369 |
| 40-50% | 13029 | 0.448 | 0.465 |
| 50-60% | 10863 | 0.550 | 0.562 |
| 60-70% | 9763 | 0.649 | 0.660 |
| 70-80% | 8838 | 0.749 | 0.744 |
| 80-90% | 8513 | 0.852 | 0.836 |
| 90-100% | 12517 | 0.956 | 0.940 |

## Rebounds (lines 4, 6, 8, 10, 12+; 63,305 player-games, 316,525 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1036 | 0.3365 |
| Poisson (no extra spread) | 0.0991 | 0.3254 |
| SportsPilot without pace/defense | 0.0981 | 0.3134 |
| NBA-PROPS-v1.0 | 0.0981 | 0.3132 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 170390 | 0.024 | 0.028 |
| 10-20% | 36466 | 0.145 | 0.145 |
| 20-30% | 24396 | 0.248 | 0.244 |
| 30-40% | 18774 | 0.348 | 0.342 |
| 40-50% | 15290 | 0.449 | 0.437 |
| 50-60% | 13191 | 0.548 | 0.529 |
| 60-70% | 10799 | 0.649 | 0.627 |
| 70-80% | 9790 | 0.749 | 0.728 |
| 80-90% | 8399 | 0.850 | 0.819 |
| 90-100% | 9030 | 0.953 | 0.930 |

## Assists (lines 2, 4, 6, 8, 10+; 63,305 player-games, 316,525 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.0899 | 0.2974 |
| Poisson (no extra spread) | 0.0852 | 0.2766 |
| SportsPilot without pace/defense | 0.0848 | 0.2710 |
| NBA-PROPS-v1.0 | 0.0848 | 0.2708 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 185737 | 0.018 | 0.021 |
| 10-20% | 29449 | 0.146 | 0.150 |
| 20-30% | 19043 | 0.248 | 0.253 |
| 30-40% | 15830 | 0.349 | 0.354 |
| 40-50% | 13929 | 0.448 | 0.448 |
| 50-60% | 11472 | 0.549 | 0.538 |
| 60-70% | 9971 | 0.650 | 0.647 |
| 70-80% | 9211 | 0.749 | 0.737 |
| 80-90% | 9559 | 0.851 | 0.843 |
| 90-100% | 12324 | 0.955 | 0.946 |

## Threes (lines 1, 2, 3, 4, 5+; 63,305 player-games, 316,525 line checks)

| Method | Brier | Log loss |
|---|---|---|
| Last-10-games hit rate | 0.1204 | 0.3819 |
| Poisson (no extra spread) | 0.1148 | 0.3641 |
| SportsPilot without pace/defense | 0.1146 | 0.3592 |
| NBA-PROPS-v1.0 | 0.1145 | 0.3591 |

| Our chance | n | Avg predicted | Actually hit |
|---|---|---|---|
| 0-10% | 151323 | 0.026 | 0.035 |
| 10-20% | 38919 | 0.146 | 0.163 |
| 20-30% | 26408 | 0.248 | 0.266 |
| 30-40% | 20584 | 0.348 | 0.358 |
| 40-50% | 17281 | 0.449 | 0.453 |
| 50-60% | 15015 | 0.549 | 0.547 |
| 60-70% | 14304 | 0.650 | 0.649 |
| 70-80% | 13787 | 0.749 | 0.732 |
| 80-90% | 12291 | 0.848 | 0.839 |
| 90-100% | 6613 | 0.934 | 0.914 |

## Limits

- Assumes normal minutes. It does not know about injuries, rest days, blowouts or a teammate being out, which can swing minutes a lot.
- Player data comes from the last data snapshot; players traded since then keep their old team until the snapshot is refreshed.
- Same-game correlations (e.g. a player's points and assists, or two teammates) are not modeled yet, so parlays built from these are still theoretical.
- Calibration on past seasons is not proof of profit against Polymarket prices.
