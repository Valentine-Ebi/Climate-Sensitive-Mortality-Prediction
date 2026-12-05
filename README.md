# Climate Sensitive Mortality Classification

## Project question

Can demographic, weather, seasonal, and geographic information identify death records labeled `is_climate_sensitive` at sites not seen during training?

Each row is a recorded death. The project classifies the supplied label; it does not estimate population mortality risk or establish that climate caused a particular death. The source files do not explain how the label was assigned.

## Data

- `Data/Raw/Train.csv`: 3,146 labeled records; 2,047 (65.1%) have a positive label.
- `Data/Raw/Test.csv`: 1,030 unlabeled records for final scoring.
- `Data/Raw/data_dictionary.csv`: definitions for the supplied columns.
- `Data/Raw/downloaded_climate_features_data_dictionary.csv`: definitions for potential rainfall, temperature, vegetation, and terrain enrichment fields. Those fields are **not present** in the supplied train or test tables and are not used by the model.

All test records have coordinate pairs absent from training. Validation therefore holds out connected sites, keeping shared location names and coordinates in the same fold.

## Run in VS Code

Use Python 3.12, install `requirements.txt` into a virtual environment, select that interpreter as the notebook kernel, and run [the notebook](Notebook/climate_sensitive_mortality.ipynb) from top to bottom. The notebook resolves data paths relative to either the repository root or the `Notebook` directory.

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

The notebook contains data checks, exploratory analysis, five model comparisons, site held-out validation, a later-period check, subgroup error analysis, threshold tradeoffs, feature dependence, and final scoring. Each code cell has a markdown heading, an action comment, and an output interpretation.

## Results and outputs

The forest has the highest connected-site held-out PR-AUC: **0.847**, versus **0.642** for a prior-only baseline. Its PR-AUC on 2019–2022 records after fitting earlier records is **0.587**. At a 0.5 threshold, it misses every labeled positive aged 50 or above in held-out folds. These findings limit its use to a research ranking prototype.

- `Data/Processed/Test_predictions.csv` contains one score per test ID. No binary cutoff is recommended.
- `Models/climate_sensitive_pipeline.joblib` contains the fitted preprocessing and model pipeline. Apply the notebook's `make_features` function to raw records before scoring with this file.

Before operational use, confirm the label definition and provenance, obtain labeled validation outcomes from new sites and later periods, review errors in older age groups, and define the relative cost of missed and unnecessary reviews.
