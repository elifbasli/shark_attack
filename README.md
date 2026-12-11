# Shark Sense: Shark Attack Data Analysis

This project explores a shark-attack dataset as a team data-analysis project. The notebooks clean and analyze the data to investigate when and where incidents occur, which activities are associated with them, and how factors such as season and fatality appear in the records. The project presentation frames the work around understanding human–shark interactions and supporting safer coexistence.

## Project files

- `Shark_atacks_file.xls` — source spreadsheet (the filename is spelled this way in the provided file).
- `shark_attacks_combined.ipynb` — combined analysis notebook, including data preparation and visualizations.
- `shark_attacks_Dounia.ipynb` — Dounia's analysis notebook.
- `shark_attacks_elif.ipynb` — Elif's analysis notebook.
- `shark_attacks_simao.ipynb` — Simão's analysis notebook.
- `shark_attacks.ipynb` — Initial analysis notebook.
- `Shark_Attacks_Shark_Sense.pptx` — presentation of the project and findings.

The notebooks explore topics including activity categories, fatal versus non-fatal records, changes across time periods, and seasonal patterns by hemisphere.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- matplotlib
- `xlrd` to read the legacy `.xls` workbook

Install any missing packages from a notebook cell with:

```python
%pip install pandas matplotlib xlrd
```

## Run the analysis

1. Keep the spreadsheet in the same folder as the notebooks, or update the path in the notebook's data-loading cell.
2. Open a notebook in Jupyter or VS Code and run its cells from top to bottom.

For a portable relative path, load the workbook like this:

```python
import pandas as pd

sharks_df = pd.read_excel("Shark_atacks_file.xls")
```

Some notebooks contain file paths specific to the original author's computer. Replace those paths with the relative path above (or another path that exists on your computer) before running them.

## Notes

- The source spreadsheet contains roughly 7,000 recorded incidents and 23 columns, as described in the presentation.
- The source data is not necessarily complete or consistently formatted. Treat missing, ambiguous, and unconfirmed records carefully, and state any filtering or cleaning choices when interpreting results.
- The notebooks are exploratory analyses; charts describe patterns in the recorded dataset and do not by themselves establish causes.
