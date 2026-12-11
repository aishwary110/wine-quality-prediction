# Wine Quality Prediction Using Machine Learning

A regression project comparing Linear Regression, k-Nearest Neighbours, and Decision Tree models to estimate sensory wine-quality scores from physicochemical measurements.

## Project structure

- `data/`: add the raw CSV dataset(s) here.
- `notebooks/Wine_Quality_Prediction_Portfolio.ipynb`: analysis notebook.
- `requirements.txt`: Python dependencies.

## Dataset setup

Download the red and white CSV files from the [UCI Wine Quality dataset](https://doi.org/10.24432/C56S3T), then place `winequality-red.csv` and `winequality-white.csv` in `data/`. Both files are semicolon-delimited. The notebook also supports the combined `wine-quality-white-and-red.csv` file used by the original project.

## Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Wine_Quality_Prediction_Portfolio.ipynb
```

## Models and evaluation

- Linear Regression
- kNN Regression (`k=5`)
- Decision Tree Regression (`max_depth=5`)
- MAE, RMSE, R-squared, and 5-fold cross-validation RMSE

Preprocessing is implemented inside scikit-learn pipelines to avoid fitting scalers or imputers on the test set. The notebook reports results when run with the dataset; no new performance numbers are claimed in this README.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook.

## Dataset citation

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Wine Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56S3T. Licensed CC BY 4.0.
