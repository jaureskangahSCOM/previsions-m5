# Daily Sales Forecasting: M5 (CA_1, FOODS)

Comparison of four forecasting methods on the daily sales of one store (CA_1) and one product category (FOODS) from the M5 dataset, validated over several 28-day test windows.

## Data

Dataset: *M5 Forecasting – Accuracy* (Kaggle).

The files `sales_train_evaluation.csv` and `calendar.csv` are not included in this repository. To get them:
1. Accept the competition rules on Kaggle.
2. Download the data.
3. Place both files in the `data/` folder.

**[View the full notebook with results on nbviewer](https://nbviewer.org/github/jaureskangahSCOM/previsions-m5/blob/main/notebooks/analyse_m5.ipynb)**

## Contents

- `notebooks/analyse_m5.ipynb`: full analysis, with explanations.
- `requirements.txt`: Python dependencies.

## Methods compared

- Naïve (last value)
- Moving average (7 days)
- Simple exponential smoothing
- Holt-Winters (trend and weekly seasonality)

Metrics: MAE, RMSE, bias. MAPE is excluded because sales are zero on some days (store closures).

## Main results

Holt-Winters has the lowest mean MAE (about 215 units) across three 28-day windows, against about 516 for the moving average. Simple exponential smoothing gives the same results as the naïve method on this series.

## Limits

- The series is an aggregate of about 1,400 products.
- Three test windows only.
- Store closures on 25 December are kept in the data.
- SNAP days, prices and promotions are not modelled.
