# Wine Quality Prediction Using Machine Learning

This project investigates how physicochemical measurements relate to wine quality scores using the UCI Wine Quality dataset. It includes the recovered original analysis and a reproducible portfolio notebook comparing three regression baselines.

## Repository contents

- `notebooks/Wine_Quality_Prediction_Portfolio.ipynb` — cleaned, reproducible notebook with EDA, preprocessing, model comparison, cross-validation, and diagnostics.
- `notebooks/wine_quality_project_original.ipynb` — recovered original notebook, preserved separately.
- `requirements.txt` — Python dependencies.
- `data/` — place the source CSV files here; raw data is not committed.

## Dataset setup

Download the UCI archive from the [Wine Quality dataset page](https://doi.org/10.24432/C56S3T). Extract these two files into the repository's `data/` directory:

- `winequality-red.csv`
- `winequality-white.csv`

The source CSV files are semicolon-delimited. The notebook combines them and adds a `wine_type` feature.

## Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Wine_Quality_Prediction_Portfolio.ipynb
```

## Models and evaluation

The portfolio notebook compares:
- Linear Regression
- k-Nearest Neighbours Regression (k=5)
- Decision Tree Regression (max_depth=5)

Evaluation includes MAE, RMSE, R-squared, and five-fold cross-validation RMSE. Preprocessing is contained inside scikit-learn pipelines to avoid fitting transformations on the held-out test partition.

## Baseline results

With the fixed 80/20 split (`random_state=42`), the notebook produced:

| Model | Test MAE | Test RMSE | Test R² | Mean CV RMSE |
|---|---:|---:|---:|---:|
| kNN (k=5) | 0.5291 | 0.7008 | 0.3350 | 0.7116 |
| Linear Regression | 0.5644 | 0.7357 | 0.2672 | 0.7348 |
| Decision Tree (depth 5) | 0.5685 | 0.7427 | 0.2530 | 0.7446 |

kNN had the lowest RMSE among these three baselines. These results indicate moderate predictive performance and are specific to this split and preprocessing setup.

## Limitations

The combined dataset contains 6,497 records, including 1,177 exact duplicate rows. Duplicates are reported but retained in this baseline; they may affect evaluation. The target is an ordinal sensory score treated as a regression target. Results do not establish causal relationships. Consider deduplication, repeated splits, and further model tuning as future extensions.


## Visual exploration

### Wine quality score distribution

![Wine quality score distribution](images/wine-quality-distribution.svg)

### Correlation with quality

![Correlation with wine quality](images/correlation-with-quality.svg)

These charts are descriptive summaries of the combined UCI red and white wine dataset.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook.

## Dataset citation

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Wine Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56S3T.
