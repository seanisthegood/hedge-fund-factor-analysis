# Hedge Fund Factor Analysis

An undergraduate project for **ECO 3630** studying how hedge fund alpha changes across CAPM, Fama–French three-factor (FF3), Fama–French five-factor (FF5), and a six-factor model. Alpha is the part of a fund's average return left unexplained by a model.

## Rerun the final analysis

**All data needed for the final regression notebook are included in this repo.** You do not need Google Drive or Colab to run it.

1. Download or clone this repo.
2. Open a terminal in the main project folder and run:

   ```powershell
   python -m pip install -r requirements.txt
   jupyter notebook
   ```

3. Open [notebooks/Regression_Notebook.ipynb](notebooks/Regression_Notebook.ipynb).
4. Choose **Kernel → Restart Kernel and Run All Cells** (or the equivalent Run All option in your Jupyter version).

This reruns the models, tables, charts, and model comparisons used in the paper and presentation. Each model uses the same months for each fund, with at least 12 matched monthly observations.

## What is in each notebook?

| Notebook | What it does |
| --- | --- |
| [Regression_Notebook.ipynb](notebooks/Regression_Notebook.ipynb) | Final models, results, and comparisons |
| [hedge_fund_intake_eda.ipynb](notebooks/hedge_fund_intake_eda.ipynb) | Cleans the raw fund data and explores the sample |
| [prepare_standard_factors.ipynb](notebooks/prepare_standard_factors.ipynb) | Reads saved Kenneth French ZIP files to rebuild FF3 and FF5 |
| [factor_data_preparation.ipynb](notebooks/sources/factor_data_preparation.ipynb) | Original market-factor preparation, including the earlier daily-price USD method |
| [ECO_3630_Project_Research.ipynb](notebooks/sources/ECO_3630_Project_Research.ipynb) | Later market-factor research and preparation |

The last two notebooks preserve the original source work. They overlap and include earlier exploratory sections and Colab paths. Use the regression notebook above to rerun the final analysis.

## Where did the inputs come from?

The regression reads the following eight files. The cleaned fund file is in `data/hedge_funds/processed/`; the seven factor files are in `data/factors/processed/`.

| Input file | Source |
| --- | --- |
| `tass_usd_monthly_clean.parquet` | Lipper/TASS hedge fund data accessed through WRDS, cleaned in the intake/EDA notebook |
| `ff3_monthly.csv` | Kenneth French Data Library: market, size, value, and risk-free rate; also supplies the CAPM inputs |
| `ff5_monthly.csv` | Kenneth French Data Library: market, size, value, profitability, investment, and risk-free rate |
| `sp500_monthly_total_returns.csv` | Yahoo Finance S&P 500 Total Return Index, ticker `^SP500TR` |
| `USD_Factor_Monthly_2009_2026.csv` | Yahoo Finance U.S. Dollar Index, ticker `DX-Y.NYB`, converted to monthly returns |
| `VIX_Factor_Monthly_2009_2026.csv` | FRED `VIXCLS`; change in the month-end VIX level |
| `aaa_synthetic_monthly_bond_returns.csv` | Estimated bond returns calculated from FRED Aaa corporate yields (`DAAA`), assuming duration 7 |
| `synthetic_credit_factor_monthly.csv` | Estimated Baa corporate return minus estimated Treasury return, using FRED `DBAA` and `DGS20`, assuming duration 12 |

The market-factor calculations are in the two source notebooks listed above. The small product/company lookup used by the EDA is included in `data/hedge_funds/reference/`.

## Optional: rebuild the fund cleaning and EDA

You only need the large raw CSV if you want to repeat the cleaning and EDA:

1. [Download the raw CSV from Google Drive](https://drive.google.com/file/d/1DfaABs-RFspQhD783IvtU_pG7JGB_Frl/view) (about 447 MB).
2. Create `data/hedge_funds/raw/` and save it there as `lipper_raw_export.csv`.
3. Open `notebooks/hedge_fund_intake_eda.ipynb` and run its cells in order.

This saves a new cleaned fund file. The raw-data folder is ignored by Git.

## Rebuilding factors

The FF3/FF5 source ZIP files from the September 2026 release are included in `data/factors/raw/`. The standard-factor preparation notebook rebuilds them and saves comparison copies in `data/factors/rebuilt/`.

The other source notebooks show how market factors were collected and calculated. Fresh downloads can differ from the saved inputs, and not every original raw download is archived. **Use the included processed files to reproduce the submitted analysis.**

For USD, the earlier notebook takes the last daily closing price each month; David's research notebook downloads monthly prices directly. The saved regression data agree with the earlier version in the checks performed. David's saved output differs in three month-end levels (May 2010, March 2018, and May 2021) and six monthly returns. The exact reason is unconfirmed without the original raw download.

## Main finding

Across 6,553 matched products, moving from CAPM to FF5 increases the median fund-level alpha by **0.040 percentage points per month**, while alpha falls for **33.1%** of products. FF5 improves the typical model fit, but adding factors does not automatically reduce alpha.

Live products have higher median alpha than Graveyard products in all four models. Under FF5, median monthly alpha is **0.165% for Live products** versus **0.004% for Graveyard products**. This describes the sample; it does not show that remaining active causes higher alpha.

These are historical estimates, not proof of manager skill or future returns. The regression notebook discusses the limitations.

The paper is [ECO 3630.pdf](ECO%203630.pdf), the presentation is [Hedge Funds Explained.pptx](Hedge%20Funds%20Explained.pptx), and selected figures are in [Images/](Images/).
