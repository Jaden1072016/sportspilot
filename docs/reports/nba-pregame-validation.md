# NBA pregame model: walk-forward validation

Generated 2026-12-12T04:21:02.148Z by `app/scripts/nba/train-pregame.mjs`. Data snapshot built 2026-12-12T04:20:57Z, last game 2026-12-10.

**Method.** For each test season S, every model is fit only on seasons 2010..S-1 and evaluated on S. Team ratings are updated game by game using results available before tip-off. The ESPN-published sportsbook spread is shown as a **comparison baseline only**; it is never a model input.

Rating hyperparameters tuned on 2010-2016 only: k=0.035, carry=0.65, cap=24. Margin RMSE on tuning seasons 11.93 pts.

## All test games (2019-2027, n=10580)

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Home-court only (constant) | 0.2476 | 0.6884 | 0.556 | 0.0284 |
| Win-percentage (legacy v0.1 input) | 0.2239 | 0.6386 | 0.634 | 0.0306 |
| Margin rating only | 0.2176 | 0.6246 | 0.651 | 0.0064 |
| NBA-PREGAME-v1.0 base | 0.2171 | 0.6237 | 0.653 | 0.0159 |

## Same games, where an ESPN market line exists (n=10573)

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Home-court only (constant) | 0.2476 | 0.6884 | 0.556 | 0.0285 |
| Win-percentage (legacy v0.1 input) | 0.2238 | 0.6386 | 0.634 | 0.0307 |
| Margin rating only | 0.2175 | 0.6245 | 0.651 | 0.0065 |
| NBA-PREGAME-v1.0 base | 0.2170 | 0.6236 | 0.653 | 0.0158 |
| Sportsbook spread (comparison only) | 0.2072 | 0.6008 | 0.676 | 0.0117 |

## Lineup-aware variant (lineup-confirmed scenario, n=10579)

Uses who actually played (from the box score) to measure missing rotation value. This is what the model can do **only when a verified inactive list is available before tip**. Late scratches make the live version weaker than this.

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Base (no availability) | 0.2171 | 0.6237 | 0.653 | 0.0159 |
| Lineup-aware | 0.2127 | 0.6133 | 0.662 | 0.0070 |
| Lineup-aware, market-line games only (n=10572) | 0.2127 | 0.6132 | 0.662 | 0.0069 |
| Sportsbook spread on same games | 0.2072 | 0.6008 | 0.676 | 0.0117 |

## Paired bootstrap, log-loss difference (negative = first model better), 95% interval

- Base vs win-percentage baseline: -0.0149 [-0.0188, -0.0110]
- Base vs rating-only: -0.0008 [-0.0022, 0.0006]
- Base vs sportsbook line: 0.0228 [0.0186, 0.0266]
- Lineup-aware vs base: -0.0105 [-0.0132, -0.0073]

## By season (base model vs market line)

| Season | n | Base Brier | Base log loss | Market log loss (n) |
|---|---|---|---|---|
| 2019 | 1312 | 0.2126 | 0.6133 | 0.5974 (1312) |
| 2020 | 1143 | 0.2211 | 0.6322 | 0.6110 (1137) |
| 2021 | 1165 | 0.2268 | 0.6457 | 0.6210 (1165) |
| 2022 | 1323 | 0.2194 | 0.6301 | 0.6061 (1323) |
| 2023 | 1320 | 0.2276 | 0.6479 | 0.6259 (1320) |
| 2024 | 1319 | 0.2106 | 0.6085 | 0.5842 (1319) |
| 2025 | 1321 | 0.2102 | 0.6065 | 0.5860 (1321) |
| 2026 | 1322 | 0.2071 | 0.6021 | 0.5785 (1321) |
| 2027 | 355 | 0.2286 | 0.6505 | 0.6018 (355) |

## Calibration of base model (all test games)

| Band | n | Mean predicted | Observed | Observed 95% CI |
|---|---|---|---|---|
| 0-10% | 36 | 0.078 | 0.111 | 0.044-0.253 |
| 10-20% | 317 | 0.161 | 0.170 | 0.133-0.216 |
| 20-30% | 772 | 0.255 | 0.278 | 0.248-0.311 |
| 30-40% | 1234 | 0.351 | 0.365 | 0.338-0.392 |
| 40-50% | 1546 | 0.452 | 0.464 | 0.439-0.489 |
| 50-60% | 1971 | 0.551 | 0.555 | 0.533-0.577 |
| 60-70% | 1904 | 0.648 | 0.633 | 0.611-0.654 |
| 70-80% | 1626 | 0.748 | 0.728 | 0.706-0.749 |
| 80-90% | 1001 | 0.843 | 0.807 | 0.782-0.830 |
| 90-100% | 173 | 0.923 | 0.884 | 0.828-0.924 |

## Calibration of lineup-aware model

| Band | n | Mean predicted | Observed | Observed 95% CI |
|---|---|---|---|---|
| 0-10% | 34 | 0.077 | 0.029 | 0.005-0.149 |
| 10-20% | 315 | 0.161 | 0.137 | 0.103-0.179 |
| 20-30% | 722 | 0.254 | 0.256 | 0.226-0.289 |
| 30-40% | 1264 | 0.355 | 0.355 | 0.329-0.382 |
| 40-50% | 1643 | 0.451 | 0.458 | 0.434-0.482 |
| 50-60% | 1935 | 0.551 | 0.555 | 0.532-0.577 |
| 60-70% | 1945 | 0.650 | 0.650 | 0.628-0.671 |
| 70-80% | 1600 | 0.747 | 0.743 | 0.721-0.764 |
| 80-90% | 978 | 0.843 | 0.808 | 0.782-0.831 |
| 90-100% | 143 | 0.923 | 0.958 | 0.911-0.981 |

## Reading this honestly

- Matching or slightly trailing the sportsbook line on average is expected for a public-data model; the line aggregates information (injury news, sharp money) we do not have. Beating it on average would be a surprising claim that needs much more evidence.
- Value detection does not require beating the market on average. It requires being right *where the model and the price disagree*, which must be measured with real executable prices in paper trading. That evidence does not exist yet.
- The 2027 season row is a partial season (in progress).
