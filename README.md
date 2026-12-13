# Forecasting Weekly Retail Sales for Walmart Stores

Final project for Time Series Analysis and Forecasting in the MS in Applied Data Science program at the University of Chicago, Winter 2026. Presented on March 11, 2026.

Team 7: Daiyan Chen, Jiaying (Helen) Zhong, Rachel Fu, Yingqi Chen, Clark Huang

## Question

Which forecasting method works best for weekly sales across Walmart's three store types (A, B and C)?

## Data

421,570 weekly sales records by store and department, covering 143 weeks. This is the public Walmart store sales dataset from Kaggle. The data is not included here.

## Approach

- Exploratory analysis by store type, with a focus on seasonality and holiday weeks.
- Feature engineering: sales lags of 1, 2, 4 and 52 weeks, rolling means over 4 and 8 weeks, temperature, CPI, unemployment and total markdowns.
- Three models compared on a held-out test set: SARIMAX, Holt-Winters exponential smoothing and XGBoost.

## Results

Holt-Winters was the most accurate for all three store types.

| Store type | Holt-Winters MAPE |
|---|---|
| A | 2.14% |
| B | 2.40% |
| C | 2.23% |

XGBoost reached a MAPE of 5.96%. Seasonality mattered more than the external regressors. The 52-week lag was the most important feature in XGBoost, which tells the same story.

## Files

- `walmart_sales_forecasting.ipynb` is the full analysis.
- `final_presentation.pdf` is the slide deck from the class presentation.
