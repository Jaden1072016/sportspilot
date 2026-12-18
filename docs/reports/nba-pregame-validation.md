# NBA pregame model: walk-forward validation

Generated 2026-12-18T16:51:18.629Z by `app/scripts/nba/train-pregame.mjs`. Data snapshot built 2026-12-18T16:51:16Z, last game 2026-12-17.

**Method.** For each test season S, every model is fit only on seasons 2010..S-1 and evaluated on S. Team ratings are updated game by game using results available before tip-off. The ESPN-published sportsbook spread is shown as a **comparison baseline only**; it is never a model input.

Rating hyperparameters tuned on 2010-2016 only: k=0.035, carry=0.65, cap=24. Margin RMSE on tuning seasons 11.93 pts.

## All test games (2019-2027, n=10624)

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Home-court only (constant) | 0.2476 | 0.6885 | 0.556 | 0.0286 |
| Win-percentage (legacy v0.1 input) | 0.2239 | 0.6386 | 0.634 | 0.0308 |
| Margin rating only | 0.2176 | 0.6245 | 0.651 | 0.0062 |
| NBA-PREGAME-v1.0 base | 0.2171 | 0.6237 | 0.653 | 0.0159 |

## Same games, where an ESPN market line exists (n=10617)

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Home-court only (constant) | 0.2477 | 0.6885 | 0.556 | 0.0287 |
| Win-percentage (legacy v0.1 input) | 0.2238 | 0.6385 | 0.634 | 0.0310 |
| Margin rating only | 0.2175 | 0.6244 | 0.651 | 0.0063 |
| NBA-PREGAME-v1.0 base | 0.2170 | 0.6235 | 0.653 | 0.0157 |
| Sportsbook spread (comparison only) | 0.2071 | 0.6008 | 0.676 | 0.0117 |

## Lineup-aware variant (lineup-confirmed scenario, n=10623)

Uses who actually played (from the box score) to measure missing rotation value. This is what the model can do **only when a verified inactive list is available before tip**. Late scratches make the live version weaker than this.

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Base (no availability) | 0.2171 | 0.6237 | 0.653 | 0.0158 |
| Lineup-aware | 0.2127 | 0.6132 | 0.662 | 0.0066 |
| Lineup-aware, market-line games only (n=10616) | 0.2126 | 0.6131 | 0.662 | 0.0063 |
| Sportsbook spread on same games | 0.2071 | 0.6008 | 0.676 | 0.0117 |

## Paired bootstrap, log-loss difference (negative = first model better), 95% interval

- Base vs win-percentage baseline: -0.0149 [-0.0193, -0.0103]
- Base vs rating-only: -0.0009 [-0.0023, 0.0006]
- Base vs sportsbook line: 0.0228 [0.0191, 0.0266]
- Lineup-aware vs base: -0.0105 [-0.0134, -0.0078]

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
| 2027 | 399 | 0.2267 | 0.6457 | 0.6002 (399) |

## Calibration of base model (all test games)

| Band | n | Mean predicted | Observed | Observed 95% CI |
|---|---|---|---|---|
| 0-10% | 36 | 0.078 | 0.111 | 0.044-0.253 |
| 10-20% | 318 | 0.161 | 0.170 | 0.133-0.215 |
| 20-30% | 778 | 0.255 | 0.279 | 0.249-0.311 |
| 30-40% | 1241 | 0.351 | 0.363 | 0.336-0.390 |
| 40-50% | 1550 | 0.452 | 0.465 | 0.440-0.490 |
| 50-60% | 1981 | 0.551 | 0.555 | 0.533-0.577 |
| 60-70% | 1910 | 0.648 | 0.632 | 0.611-0.654 |
| 70-80% | 1629 | 0.748 | 0.728 | 0.706-0.749 |
| 80-90% | 1007 | 0.843 | 0.807 | 0.782-0.831 |
| 90-100% | 174 | 0.923 | 0.885 | 0.829-0.924 |

## Calibration of lineup-aware model

| Band | n | Mean predicted | Observed | Observed 95% CI |
|---|---|---|---|---|
| 0-10% | 34 | 0.077 | 0.029 | 0.005-0.149 |
| 10-20% | 316 | 0.161 | 0.139 | 0.105-0.182 |
| 20-30% | 725 | 0.254 | 0.255 | 0.225-0.288 |
| 30-40% | 1269 | 0.355 | 0.355 | 0.329-0.381 |
| 40-50% | 1655 | 0.451 | 0.457 | 0.433-0.481 |
| 50-60% | 1945 | 0.551 | 0.554 | 0.532-0.576 |
| 60-70% | 1949 | 0.650 | 0.650 | 0.629-0.671 |
| 70-80% | 1606 | 0.747 | 0.743 | 0.722-0.764 |
| 80-90% | 980 | 0.843 | 0.808 | 0.782-0.832 |
| 90-100% | 144 | 0.923 | 0.958 | 0.912-0.981 |

## Reading this honestly

- Matching or slightly trailing the sportsbook line on average is expected for a public-data model; the line aggregates information (injury news, sharp money) we do not have. Beating it on average would be a surprising claim that needs much more evidence.
- Value detection does not require beating the market on average. It requires being right *where the model and the price disagree*, which must be measured with real executable prices in paper trading. That evidence does not exist yet.
- The 2027 season row is a partial season (in progress).
