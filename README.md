# Does Machine Learning Improve Short-Term Stock Selection After Trading Costs?
*Evidence from US Technology Stocks, 2022–2025*

**Edmond Youssef Farhat** | AI for Finance, MiF AG-1 | Individual capstone, Type A (Free Application)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edmondfarhat-collab/Edmond_Farhat_Capstone/blob/main/Farhat_Edmond_Capstone_Code.ipynb)

This repository contains the notebook that produces every result, table and figure in the capstone manuscript.

## Question
Can nonlinear machine-learning models (random forest, XGBoost) that combine recent returns, abnormal volume, volatility and liquidity pick better technology stocks over a ten-session horizon than a conventional momentum rule, after transaction costs?

## Design in one paragraph
Daily Yahoo Finance prices for 320 technology-oriented US stocks (2022–2025). Ten price- and volume-based features forecast each stock's ten-session return relative to QQQ. Models are trained on 2022–2023, tuned on 2024 and tested once on 2025. Each model drives a long-only portfolio that buys the top 10% every ten sessions at the next open and pays 25 bp per dollar traded. Benchmarks: 21-session momentum, an equal-weight portfolio of the same universe, and QQQ.

## Headline result (2025, net of 25 bp)
| Strategy | Net return | Sharpe |
|---|---:|---:|
| Random Forest (AI strategy) | 6.1% | 0.39 |
| 21-session momentum | 5.5% | 0.36 |
| Equal-weight universe | 6.1% | 0.35 |
| QQQ | 18.6% | 0.84 |

No model ranked stocks better than chance (all rank ICs negative, none significant), and the Sharpe difference against momentum is within noise (95% bootstrap interval −0.56 to +0.72). Full analysis in the manuscript.

## How to run

**Option 1: Google Colab.** Click the *Open in Colab* button above and choose *Runtime → Run all* (accept the "not authored by Google" warning). Missing packages install automatically.

**Option 2: VS Code (or Jupyter) on your own computer**
1. Install Python 3.10+ and, in VS Code, the **Python** and **Jupyter** extensions (Microsoft).
2. Open this folder in VS Code and, in the terminal, create an environment and install the packages:
   ```bash
   python -m venv .venv
   # macOS/Linux:  source .venv/bin/activate
   # Windows:      .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Open `Farhat_Edmond_Capstone_Code.ipynb`, click **Select Kernel** (top right) and choose the `.venv` environment.
4. Click **Run All**. The notebook downloads data from Yahoo Finance (internet needed) and takes about 5 minutes. Outputs are written to `outputs_market/`.

macOS note: if XGBoost reports that `libomp` cannot be loaded, run `brew install libomp` and restart the kernel.

## Reproducibility
* `MODE = "market"` (default) downloads fresh data. A same-day re-download reproduced all main results to within 10⁻⁶; Yahoo may revise adjusted prices over time.
* `MODE = "csv"` loads a saved snapshot (`raw_snapshot.csv`, not included here because Yahoo data may not be redistributed) and reproduces every table exactly. Snapshot SHA-256 for the reported run: `c06d96116960d44efcb03227e5a2a14ef3643799f1f773d2641eba563dddf50e`.
* `MODE = "smoke"` runs on synthetic data as a software test only.
* All random procedures use seed 42.

## Output files (in `outputs_market/`)
| File | Manuscript |
|---|---|
| `sample_summary.csv` | Table 3 |
| `validation_metrics.csv` | Table 2, Annex B1 |
| `test_forecast_metrics.csv` | Table 4 |
| `portfolio_metrics.csv`, `cost_sensitivity.csv` | Table 5, Figure 4 |
| `ic_significance.csv`, `long_short_spread.csv`, `market_exposure.csv`, `sharpe_bootstrap.csv` | Table 6 |
| `half_year_robustness.csv`, `robustness_2024_test.csv`, `sensitivity_capped_target.csv` | Table 7 |
| `test_error_analysis.csv` | Annex B2 |
| `validation_importance.csv` | Figure 3 |
| `daily_nav.csv`, `trade_audit.csv`, `coverage.csv`, `run_metadata.json` | Figure 2, data audit, Annex C |

## Data note
The 346 candidate tickers come from a retrospective Bloomberg screen (Appendix E of Bugna, 2026); 320 have Yahoo data. The list is not a point-in-time index, so results are subject to survivorship bias, as discussed in the manuscript.
