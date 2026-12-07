# Hedge Fund Factor Analysis

An undergraduate research project for **ECO 3630** examining how estimated hedge fund alpha changes under different factor models. The analysis compares CAPM, the Fama–French three- and five-factor models, and a project-specific six-factor model. It also compares investment strategies and Live versus Graveyard products.

## Main findings

The current notebook compares **6,553 products** using the same monthly observations within each product across all four models.

- Moving from CAPM to FF5 increases the median within-product alpha by **0.040 percentage points per month**. Alpha declines for **33.1%** of products.
- Median adjusted R² increases, indicating that FF5 explains more variation in returns after accounting for its additional factors.
- The median CAPM-to-FF5 alpha change is **+0.025 percentage points** for Live products and **+0.046 percentage points** for Graveyard products.

Better model fit does not necessarily mean lower alpha. These are changes in estimates fitted to the same historical returns, not changes in the returns investors actually earned. Results reflect the current data and sample settings and may change when the analysis is rerun with different inputs.

## Repository guide

| File or folder | Contents |
| --- | --- |
| [`notebooks/hedge_fund_intake_eda.ipynb`](notebooks/hedge_fund_intake_eda.ipynb) | Data intake, cleaning, exploratory charts, and sample filtering |
| [`notebooks/Regression_Notebook.ipynb`](notebooks/Regression_Notebook.ipynb) | Model estimates, consistent model evaluations, and final alpha comparisons |
| `data/hedge_funds/processed/` | Cleaned fund panel used by the regression notebook |
| `data/factors/processed/` | Monthly factor CSV files |
| [`Images/`](Images/) | Selected project figures |
| [`Hedge Funds Explained.pptx`](Hedge%20Funds%20Explained.pptx) | Project presentation |

## Data

The fund data come from the **Lipper/TASS hedge fund database accessed through WRDS**. The intake notebook examines USD-denominated observations, reporting frequency, missing data, fund characteristics, and Live/Graveyard status.

The original raw export is too large for this repository and is stored separately. A clone alone is therefore not sufficient to reproduce the raw-data intake. Users reproducing that stage need their own access to the source export and the corresponding product/company lookup file.

To run the regression analysis directly, the following files must be present locally:

```text
data/
├── hedge_funds/
│   └── processed/
│       └── tass_usd_monthly_clean.parquet
└── factors/
    └── processed/
        ├── ff3_monthly.csv
        ├── ff5_monthly.csv
        ├── sp500_monthly_total_returns.csv
        ├── synthetic_credit_factor_monthly.csv
        ├── aaa_synthetic_monthly_bond_returns.csv
        ├── USD_Factor_Monthly_2009_2026.csv
        └── VIX_Factor_Monthly_2009_2026.csv
```

These paths describe files needed on your computer; they do not imply that every dataset is distributed through GitHub.

## Running the notebooks

Use a Python environment with Jupyter, pandas, NumPy, Matplotlib, seaborn, statsmodels, and a Parquet reader such as pyarrow. For example:

```powershell
python -m pip install notebook pandas numpy matplotlib seaborn statsmodels pyarrow
jupyter notebook
```

Run these commands from the repository's main folder. Open `notebooks/Regression_Notebook.ipynb` and run its cells in order. Its paths work when Jupyter starts in either the repository's main folder or its `notebooks/` folder. The cleaned Parquet file lets you run the regression notebook without rerunning the raw-data intake.

**Reproducing the EDA:** its current setup cell uses Google Colab and mounts Google Drive. It expects the raw export at `MyDrive/Hedge Fund Research/raw_data/hedge_funds/lipper_raw_export.csv` and the lookup file in the same folder. It writes the cleaned panel to `MyDrive/Hedge Fund Research/processed_data/hedge_funds/`. Copy that cleaned Parquet file into the local location shown above before running the local regression notebook. To use the EDA locally instead, adapt its setup cell to your local raw-data and output folders and remove the Colab-specific mount.

## Models and comparisons

| Model | Explanatory factors |
| --- | --- |
| CAPM | Fama–French market excess return |
| FF3 | Market excess return, size (SMB), and value (HML) |
| FF5 | Market excess return, size, value, profitability (RMW), and investment (CMA) |
| Six-factor | S&P 500 excess return, synthetic credit and bond returns, USD return, change in VIX, and SMB |

All models explain **fund return minus the risk-free rate**. Fund returns and monthly alpha are measured in percentage points. Saved decimal return factors are converted to the same units; the change in VIX remains in index points.

The regressions require at least **12 complete monthly observations**. All four models use a common matched sample, and products with an unidentified regression are excluded from every model. This makes within-product alpha comparisons consistent. The six-factor model uses a different exposure set rather than simply adding a sixth factor to FF5. The saved FF3 and FF5 factor series also need not be identical.

Each model receives overall summaries, strategy charts, Live/Graveyard comparisons, and nominal coefficient-significance summaries. The final Results section compares paired alpha changes, adjusted R², strategy and status patterns, and observed return-history length.

## Interpretation and limitations

The estimates describe historical associations, not proof of manager skill or future performance. Twelve observations are a short history, especially for six-factor estimates. Conventional OLS p-values do not address serial correlation, heteroskedasticity, or multiple testing.

Including Graveyard products improves coverage of non-survivors but does not eliminate reporting selection, backfill, or dependence among share classes. Product counts should not be interpreted as counts of independent investment portfolios. Latest strategy labels may differ from historical classifications. Extreme returns are retained, and the synthetic bond and credit factors are approximations. The common sample improves comparability at the cost of excluding observations with incomplete factor coverage.
