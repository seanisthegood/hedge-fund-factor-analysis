# Market-factor source notebooks

These two original Colab notebooks preserve the preparation code for the market factors used in the final regression.

| Notebook | Why it is kept |
| --- | --- |
| [ECO_3630_Project_Research.ipynb](ECO_3630_Project_Research.ipynb) | S&P 500, USD, VIX, synthetic bond and credit preparation. Its saved S&P 500, VIX, bond and credit values agree with the final inputs over the checked dates to the displayed precision. |
| [factor_data_preparation.ipynb](factor_data_preparation.ipynb) | Earlier market-factor preparation, including the daily-price approach to the USD series. |

The notebooks overlap, but preserve different source versions. Neither replaces the final CSVs used in the paper. Original cells and saved outputs are retained, including Colab paths and earlier exploratory sections. Fresh downloads may differ from the saved data.

For Fama-French preparation, use [prepare_standard_factors.ipynb](../prepare_standard_factors.ipynb). The final analysis is [Regression_Notebook.ipynb](../Regression_Notebook.ipynb). See the [input map](../../docs/DATA_PIPELINE.md) for each regression input's source.

The newer research notebook's USD output differs from the final CSV in three index levels and six associated returns. The exact cause is unconfirmed because the original daily USD download is not archived. The regression continues to use the unchanged repo CSV. The source IDs and original-file hashes are recorded in `source_manifest.json`; the saved-output comparison is in `source_output_trace.json`.
