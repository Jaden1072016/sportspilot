# NBA pregame model: walk-forward validation

Generated 2026-12-16T20:21:35.915Z by `app/scripts/nba/train-pregame.mjs`. Data snapshot built 2026-12-16T20:21:32Z, last game 2026-12-15.

**Method.** For each test season S, every model is fit only on seasons 2010..S-1 and evaluated on S. Team ratings are updated game by game using results available before tip-off. The ESPN-published sportsbook spread is shown as a **comparison baseline only**; it is never a model input.

Rating hyperparameters tuned on 2010-2016 only: k=0.035, carry=0.65, cap=24. Margin RMSE on tuning seasons 11.93 pts.

## All test games (2019-2027, n=10608)

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Home-court only (constant) | 0.2476 | 0.6884 | 0.556 | 0.0286 |
| Win-percentage (legacy v0.1 input) | 0.2239 | 0.6387 | 0.634 | 0.0308 |
| Margin rating only | 0.2176 | 0.6246 | 0.651 | 0.0063 |
| NBA-PREGAME-v1.0 base | 0.2171 | 0.6237 | 0.653 | 0.0158 |

## Same games, where an ESPN market line exists (n=10601)

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Home-court only (constant) | 0.2477 | 0.6885 | 0.556 | 0.0287 |
| Win-percentage (legacy v0.1 input) | 0.2239 | 0.6386 | 0.634 | 0.0309 |
| Margin rating only | 0.2175 | 0.6245 | 0.651 | 0.0063 |
| NBA-PREGAME-v1.0 base | 0.2171 | 0.6236 | 0.653 | 0.0156 |
| Sportsbook spread (comparison only) | 0.2072 | 0.6009 | 0.676 | 0.0116 |

## Lineup-aware variant (lineup-confirmed scenario, n=10607)

Uses who actually played (from the box score) to measure missing rotation value. This is what the model can do **only when a verified inactive list is available before tip**. Late scratches make the live version weaker than this.

| Model | Brier | Log loss | Accuracy | ECE |
|---|---|---|---|---|
| Base (no availability) | 0.2171 | 0.6238 | 0.653 | 0.0157 |
| Lineup-aware | 0.2127 | 0.6133 | 0.662 | 0.0067 |
| Lineup-aware, market-line games only (n=10600) | 0.2127 | 0.6132 | 0.662 | 0.0065 |
| Sportsbook spread on same games | 0.2072 | 0.6009 | 0.676 | 0.0117 |

## Paired bootstrap, log-loss difference (negative = first model better), 95% interval

- Base vs win-percentage baseline: -0.0149 [-0.0193, -0.0107]
- Base vs rating-only: -0.0009 [-0.0021, 0.0006]
- Base vs sportsbook line: 0.0227 [0.0188, 0.0267]
- Lineup-aware vs base: -0.0104 [-0.0136, -0.0070]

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
| 2027 | 383 | 0.2279 | 0.6489 | 0.6032 (383) |

## Calibration of base model (all test games)

| Band | n | Mean predicted | Observed | Observed 95% CI |
|---|---|---|---|---|
| 0-10% | 36 | 0.078 | 0.111 | 0.044-0.253 |
| 10-20% | 318 | 0.161 | 0.170 | 0.133-0.215 |
| 20-30% | 777 | 0.255 | 0.279 | 0.249-0.312 |
| 30-40% | 1238 | 0.351 | 0.363 | 0.337-0.391 |
| 40-50% | 1550 | 0.452 | 0.465 | 0.440-0.490 |
| 50-60% | 1976 | 0.551 | 0.554 | 0.532-0.576 |
| 60-70% | 1907 | 0.648 | 0.633 | 0.611-0.654 |
| 70-80% | 1628 | 0.748 | 0.729 | 0.706-0.750 |
| 80-90% | 1005 | 0.843 | 0.807 | 0.781-0.830 |
| 90-100% | 173 | 0.923 | 0.884 | 0.828-0.924 |

## Calibration of lineup-aware model

| Band | n | Mean predicted | Observed | Observed 95% CI |
|---|---|---|---|---|
| 0-10% | 34 | 0.077 | 0.029 | 0.005-0.149 |
| 10-20% | 316 | 0.161 | 0.139 | 0.105-0.182 |
| 20-30% | 725 | 0.254 | 0.255 | 0.225-0.288 |
| 30-40% | 1266 | 0.355 | 0.355 | 0.330-0.382 |
| 40-50% | 1652 | 0.451 | 0.457 | 0.433-0.481 |
| 50-60% | 1941 | 0.551 | 0.554 | 0.532-0.576 |
| 60-70% | 1946 | 0.650 | 0.650 | 0.629-0.671 |
| 70-80% | 1606 | 0.747 | 0.743 | 0.722-0.764 |
| 80-90% | 978 | 0.843 | 0.808 | 0.782-0.831 |
| 90-100% | 143 | 0.923 | 0.958 | 0.911-0.981 |

## Reading this honestly

- Matching or slightly trailing the sportsbook line on average is expected for a public-data model; the line aggregates information (injury news, sharp money) we do not have. Beating it on average would be a surprising claim that needs much more evidence.
- Value detection does not require beating the market on average. It requires being right *where the model and the price disagree*, which must be measured with real executable prices in paper trading. That evidence does not exist yet.
- The 2027 season row is a partial season (in progress).
