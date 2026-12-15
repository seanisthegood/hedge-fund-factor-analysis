# Archived factor sources

The French ZIP files are the original September 2026 data release used for the saved FF3/FF5 inputs. The daily VIX and Aaa yield CSVs are supporting source snapshots from Drive.

The large raw hedge fund export remains in Drive at `Hedge Fund Research/raw_data/hedge_funds/lipper_raw_export.csv`. It is not copied into GitHub. Local EDA expects only the raw export in `data/hedge_funds/raw/`; the lookup is included in `data/hedge_funds/reference/`. See the root README for the individual-file download link.

The raw USD daily history and Baa/Treasury daily legs needed to establish complete raw-source reproducibility are not included in this archive. Their acquisition code remains in `notebooks/sources/`. Do not replace final regression inputs with fresh downloads as part of cleanup.
