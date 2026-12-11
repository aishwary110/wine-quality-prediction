# Wine Quality Prediction Using Machine Learning

This project explores how physicochemical measurements relate to wine quality ratings using the UCI Wine Quality dataset. The recovered notebook contains exploratory analysis and supervised machine-learning experiments.

## Repository contents
- `notebooks/wine_quality_project_original.ipynb` — recovered analysis notebook.
- `requirements.txt` — Python dependencies.
- `data/` — place the source CSV files here (raw data is not committed).

## Dataset
Download the red and white wine datasets from the [UCI Machine Learning Repository](https://doi.org/10.24432/C56S3T). Place `winequality-red.csv` and `winequality-white.csv` in the repository root, as expected by the notebook. The CSV files are semicolon-delimited.

## Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/wine_quality_project_original.ipynb
```

## Methods and tools
The notebook includes exploratory data analysis, preprocessing, regression and classification targets, Linear Regression, Logistic Regression, Random Forest models, GridSearchCV, cross-validation, and feature-importance exploration.

Tools: Python, Pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.

## Limitations
The original CSV datasets are not included. Re-run the notebook locally using the cited source data and verify the resulting metrics before quoting model scores. The notebook is a recovered original analysis, not a newly benchmarked production pipeline.

## Dataset citation
Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Wine Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56S3T.
