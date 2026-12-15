# Data pipeline for the final paper

The authoritative analysis is [`notebooks/Regression_Notebook.ipynb`](../notebooks/Regression_Notebook.ipynb). The current paper and presentation use its 12-month, four-model matched sample. The older Drive regression uses different sample rules and must remain a separate historical analysis.

## Input map

| Input read by the regression | Preparation source and definition |
| --- | --- |
| `data/hedge_funds/processed/tass_usd_monthly_clean.parquet` | `hedge_fund_intake_eda.ipynb`, from the one externally downloaded raw Lipper CSV and the lookup included in the repo |
| `data/factors/processed/ff3_monthly.csv` | `prepare_standard_factors.ipynb`, archived French FF3 ZIP |
| `data/factors/processed/ff5_monthly.csv` | Same workflow using the archived FF5 ZIP and its own SMB series |
| `data/factors/processed/sp500_monthly_total_returns.csv` | Market preparation sources, Yahoo `^SP500TR` month-end levels and percentage changes |
| `data/factors/processed/USD_Factor_Monthly_2009_2026.csv` | USD preparation sources, Yahoo `DX-Y.NYB` levels and percentage changes; see the source-version discrepancy below |
| `data/factors/processed/VIX_Factor_Monthly_2009_2026.csv` | FRED `VIXCLS`, last available daily level each month, then index-point changes |
| `data/factors/processed/aaa_synthetic_monthly_bond_returns.csv` | FRED Aaa yields, previous monthly decimal yield / 12 minus 7 times the yield change |
| `data/factors/processed/synthetic_credit_factor_monthly.csv` | Estimated Baa return minus estimated Treasury return, using duration 12 for both legs |

Market and proxy sources are [`ECO_3630_Project_Research.ipynb`](../notebooks/sources/ECO_3630_Project_Research.ipynb), [`factor_data_preparation.ipynb`](../notebooks/sources/factor_data_preparation.ipynb). These snapshots preserve the actual source work, including earlier naming and extra exploratory sections. Their dynamic downloads are not a replacement for the saved final inputs.

## Running the current work

1. Open the repo root or `notebooks/` in Jupyter.
2. Run `Regression_Notebook.ipynb` for the final analysis using the included inputs.
3. Only if rebuilding FF3/FF5, use `prepare_standard_factors.ipynb`. It compares against the final inputs and writes separate copies to `data/factors/rebuilt/`.

The submitted workflow runs locally. To rebuild the intake, download the raw CSV using the individual Drive link in the README and save it as `data/hedge_funds/raw/lipper_raw_export.csv`. The small lookup is included in `data/hedge_funds/reference/`. No project-folder or Colab access is needed. Colab support remains optional. Rebuilding the cleaned panel is a deliberate data-preparation action; do not replace the final panel while editing the paper unless you intend to review the resulting analysis changes.

## What the source checks establish

The Drive and repo Parquet, FF3 and FF5 snapshots match byte-for-byte. S&P 500, bond and credit CSV copies also match after line-ending normalization. All matching-date S&P 500, VIX, bond and credit values checked against the newer research notebook agree to its saved display precision.

The newer research notebook's USD output differs in three month-end index levels (May 2010, March 2018, May 2021) and six returns involving those months. It uses Yahoo monthly bars, while another preparation source aggregates daily closes. The exact reason is unconfirmed because the original daily USD raw snapshot is not archived. The repo USD file remains unchanged and internally agrees with its own levels. `notebooks/sources/source_output_trace.json` records the differences.

`docs/regression_input_snapshot.json` records the current eight data-file hashes. These hashes establish the version used by the current analysis, not independent proof of each provider's data. Review any intentional data revision before updating the hashes. Raw USD and credit-leg acquisition code is preserved, but a complete archived-raw rebuild of every factor is not claimed.

## Archived work

The shared Drive's `archive/2026-12-15_cleanup/` separates earlier regressions and their results, old intermediate panels, saved website assets, and the dropped contemporary-factor extension. Required source notebooks and final input data remain available. The repo's `archive/exploratory_factors/` preserves its unused contemporary CSVs; their original preparation notebook remains in the Drive archive. Nothing here adds AI, chip, commodity, or momentum exposures to the final four models.
