# Big Data Analytics Project — Global Suicide Rates (1990–2022)

## Overview

Capstone study of global suicide rates from 1990 through 2022. The project examines economic and demographic drivers across countries, regions, and income groups, and evaluates regression models for predicting age-standardized death rates. Work spans data profiling, cleaning and feature engineering, exploratory visualization, and comparative model evaluation with time-aware cross-validation.

## Author

Sebastian Stanik

## Dataset

| File | Description |
| --- | --- |
| `suicide_rates_1990-2022.csv` | Raw granular dataset — 118,560 rows by country, year, sex, age group, and generation |
| `age_std_suicide_rates_1990-2022.csv` | Raw age-standardized dataset — 5,928 rows aggregated by country, year, and sex |
| `suicide_rates_cleaned.csv` | Cleaned granular dataset — 94,989 rows, 30 columns (deduplicated, imputed, engineered) |
| `age_std_suicide_rates_cleaned.csv` | Cleaned age-standardized dataset — 5,832 rows, 33 columns (with lagged features and scaled values) |

## Notebooks

Run in order. Each builds on the outputs of the previous.

1. **`01_data_description.ipynb`** — Data profiling, missing-value analysis, duplicate and outlier checks.
2. **`02_data_preparation.ipynb`** — Deduplication, median imputation by country, log-transform of inflation, income stratification (World Bank threshold), temporal lagged features (1/3/5-year), feature scaling.
3. **`03_data_analysis.ipynb`** — Correlation heatmaps, time-series with crisis overlays (2008 financial crisis, COVID-19), regional and income-group comparisons, demographic breakdowns.
4. **`04_model_evaluation.ipynb`** — Linear Regression (baseline), Random Forest, and Gradient Boosting evaluated via `TimeSeriesSplit` cross-validation; global and regional sub-models; feature-importance analysis.

## Requirements

- Python 3.x
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `jupyter`

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open and execute the notebooks in order (`01` → `04`).