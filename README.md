# Climate Sensitive Mortality Classification

## Overview

This project examines whether demographic, seasonal, weather, and geographic information can distinguish death records labeled **climate sensitive** from other recorded deaths. The analysis uses one reproducible Jupyter notebook to audit the supplied data, explore patterns, compare classification models, assess their errors, and score an unlabeled test set.

Each row represents a **recorded death**. The project predicts the supplied `is_climate_sensitive` label; it does not estimate an individual's chance of dying, a population mortality rate, or whether climate caused a particular death.

## Objective and business question

**Question:** Can the available information rank death records by their likelihood of carrying the climate-sensitive label at locations not seen during training?

The intended use is retrospective research and prioritization of records for further review. Success is judged primarily by performance on held-out locations, with additional checks for performance over time and across demographic groups. The resulting model is a research prototype, not a validated clinical or public health decision system.

## Data

| File | Role | Records |
| --- | --- | ---: |
| [`Data/Raw/Train.csv`](Data/Raw/Train.csv) | Labeled modeling data | 3,146 |
| [`Data/Raw/Test.csv`](Data/Raw/Test.csv) | Unlabeled data for final scoring | 1,030 |
| [`Data/Raw/data_dictionary.csv`](Data/Raw/data_dictionary.csv) | Definitions of supplied columns | — |
| [`Data/Raw/downloaded_climate_features_data_dictionary.csv`](Data/Raw/downloaded_climate_features_data_dictionary.csv) | Definitions of potential enrichment fields | — |

The training target contains **2,047 positive records (65.1%)** and 1,099 negative records. Shared predictors include age, gender, zone, death date, average/maximum/minimum temperature, precipitation, latitude, longitude, and location. `ID` identifies records and is not used as a predictor. The test file has no target labels.

The enrichment dictionary describes additional rainfall, temperature, vegetation, and terrain features, but those columns are **not present** in either modeling table. No CHIRPS, ERA5-Land, MODIS, or SRTM enrichment was joined or used in the fitted models.

### Data audit

- No missing values, duplicate IDs, shared train/test IDs, invalid ages, negative precipitation values, or inconsistent temperature ordering were found.
- Two training rows duplicate all supplied fields except their IDs. They were retained because the available fields cannot establish that the deaths are the same event.
- Training spans 2007–2022. The train and test sets share one location name but **no coordinate pairs**; all 1,030 test records are at coordinates absent from training.
- The positive label rate varies strongly by age: 83.6% for ages 0–4 and 29.6% for ages 65 and above. This makes subgroup evaluation necessary.

## Methodology

All analysis is contained in `Notebook/climate_sensitive_mortality.ipynb`

1. **Data exploration and validation.** We checked schema, missingness, identifiers, ranges, class balance, geographic coverage, and observed age/weather patterns.
2. **Feature creation.** We encoded month cyclically and used age, gender, zone, available weather measurements, and coordinates as applicable. We excluded raw location names and IDs from predictors.
3. **Pipeline construction.** We fitted imputation, scaling, and categorical encoding within each training fold to avoid preprocessing leakage.
4. **Candidate comparison.** We evaluated a prior-only baseline; demographic, weather-added, and geographic logistic regressions; and a geographic random forest.
5. **Site-held-out validation.** We used five-fold stratified group cross-validation. We connected location names and coordinate aliases into 38 site groups so a site did not appear in both portions of a fold.
6. **Robustness checks.** We fitted records before 2019 and assessed 2019–2022 records, examined errors by age, gender, and zone, compared illustrative decision thresholds, and inspected permutation importance.
7. **Test scoring.** We refitted the selected pipeline on all labeled records and saved one probability per test ID.

The separate `Test.csv` is **not used to train or compare candidate models**. Its labels are unavailable, so test-set accuracy cannot be calculated.

## Model comparison

The primary ranking measure is area under the precision–recall curve (**PR-AUC**). The other values below come from out-of-fold predictions on held-out sites; F1 uses a 0.5 threshold.

| Candidate | PR-AUC | ROC-AUC | F1 at 0.5 | Brier score |
| --- | ---: | ---: | ---: | ---: |
| Prior-only baseline | 0.642 | 0.486 | 0.788 | 0.227 |
| Demographic logistic regression | 0.800 | 0.746 | 0.811 | 0.183 |
| Weather-added logistic regression | 0.810 | 0.749 | 0.811 | 0.183 |
| Geographic logistic regression | 0.803 | 0.740 | 0.809 | 0.186 |
| **Geographic random forest (`geo_forest`)** | **0.847** | **0.769** | 0.787 | 0.187 |

The forest had the highest held-out PR-AUC, so we selected it as the **final ranking model**. We refitted it on all 3,146 labeled records before scoring the test set. Adding available weather variables raised logistic-regression PR-AUC by only 0.010 over the demographic version; we did not interpret this small gain as a strong independent weather signal.

## Robustness and interpretation

- **Temporal check:** The forest's PR-AUC is 0.587 when trained on pre-2019 records and evaluated on 2019–2022 records, compared with 0.529 for the prior-only baseline. The decline from site-held-out validation limits confidence in future-period transfer.
- **Subgroup errors:** At a 0.5 threshold, the forest's overall recall is 0.758, but recall is **0 for labeled positives aged 50–64 and 65+**. It misses 496 positive records overall in the site-held-out evaluation.
- **Threshold tradeoff:** Lowering the illustrative threshold to 0.25 raised overall recall to 0.969 and recall at 65+ to 0.665, while precision fell to 0.675 and 2,936 of 3,146 records were flagged. We did not recommend an operational threshold because review costs were unspecified and further validation was unavailable.
- **Feature dependence:** Age has the largest drop in later-period PR-AUC when permuted (0.048). Average temperature and latitude show smaller drops of about 0.01. These values describe predictive reliance, not causal effects.

## Deliverables

| Path | Contents |
| --- | --- |
| [`Notebook/climate_sensitive_mortality.ipynb`](Notebook/climate_sensitive_mortality.ipynb) | Executed analysis, plots, model comparison, diagnostics, and explanations |
| [`Data/Processed/Test_predictions.csv`](Data/Processed/Test_predictions.csv) | `ID` and `climate_sensitive_probability` for all 1,030 test records |
| [`Models/climate_sensitive_pipeline.joblib`](Models/climate_sensitive_pipeline.joblib) | Fitted preprocessing and random-forest pipeline |
| [`requirements.txt`](requirements.txt) | Pinned Python dependencies |

The prediction file contains **scores only**. We withheld binary labels because the 0.5 threshold performed poorly for older groups. In our scoring workflow, the notebook's `make_features` function created the month features expected by the serialized model.

## Reproducibility

We ran the notebook in VS Code with **Python 3.12** and the pinned dependencies in `requirements.txt`. Our environment setup used these commands:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

We selected that environment as the notebook kernel and ran the cells from top to bottom. The notebook resolves project paths relative to either the repository root or the `Notebook` directory. Its final cell writes the prediction CSV and model artifact. We validated the saved notebook with all 16 code cells executed and no cell errors, then reloaded the serialized model and reproduced all 1,030 saved scores.

## Limitations and next steps

The supplied dictionary identified the target but did **not** document how `is_climate_sensitive` was assigned. We therefore evaluated our ability to predict the supplied label without treating it as proof that climate contributed to a death. Because the data contained only death records, we did not estimate mortality rates or infer causal effects. The test set had no labels, so we could not calculate an external test accuracy.

Our site-held-out and temporal checks used the labeled training data; we did not have an independent labeled dataset from new sites or later periods. At a 0.5 threshold, the final model missed every labeled positive aged 50 or above in held-out folds. Lower thresholds recovered more positives but reduced precision and flagged substantially more records. We did not set an operational threshold because the costs of missed and unnecessary reviews were unspecified. We also excluded the additional climate fields because their source data and verified record-level joins were unavailable. These limits kept the final model in a research ranking role.
