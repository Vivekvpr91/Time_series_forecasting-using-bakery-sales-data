# Time_series_forecasting-using-bakery-sales-data
This project implements, evaluates, and compares different time-series forecasting models using StatsForecast and UtilsForecast on French bakery daily sales data.
# Time Series Forecasting & Evaluation Project

This project implements, evaluates, and compares different time-series forecasting models using **StatsForecast** and **UtilsForecast** on French bakery daily sales data.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Data Source](#data-source)
3. [Installation](#installation)
4. [Data Preprocessing](#data-preprocessing)
5. [Models Explored](#models-explored)
6. [Feature Engineering (Exogenous Variables)](#feature-engineering-exogenous-variables)
7. [Cross-Validation & Evaluation](#cross-validation--evaluation)
8. [Visualization](#visualization)

---

## Project Overview
The goal is to forecast daily sales volume for high-volume items (`BAGUETTE` and `CROISSANT`) using standard statistical methods, auto-regressive models, and models enhanced with exogenous features such as product pricing and calendar elements.

## Data Source
The dataset used in this analysis represents daily transaction sales data from a French bakery. This data was sourced from:
* **GitHub Repository**: [Marco Peixoto's YouTube Tutorials Data](https://github.com/marcopeix/youtube_tutorials/tree/main/data)
* **Specific File**: `daily_sales_french_bakery.csv`

## Installation
Install the required forecasting and utility packages:
```bash
pip install utilsforecast statsforecast
```

## Data Preprocessing
* **Filtering**: We select time series with at least 28 history points.
* **Feature Cleanup**: Extraneous columns like raw unit prices are dropped for baseline configurations, but preserved or engineered later for multivariate/exogenous forecasting.

## Models Explored
1. **Baseline Models**:
   * `Naive`: Carries the last observed value forward.
   * `HistoricAverage`: Forecasts using the mean of the entire history.
   * `WindowAverage`: Uses a rolling window average (e.g., 7 days).
   * `SeasonalNaive`: Projects the historical value from one season (e.g., 7 days) ago.
2. **Advanced Models**:
   * `AutoARIMA`: Automatic univariate ARIMA model selection.
   * `SARIMA` (Seasonal ARIMA): Captures weekly seasonal patterns.
   * `SARIMA_exog`: Seasonal ARIMA utilizing external covariates (like unit price and calendar features).

## Feature Engineering (Exogenous Variables)
To boost accuracy, we generated features from historical timestamps:
* **Fourier Features**: Modeled weekly patterns using sine and cosine waves.
* **Calendar Features**: Extracted temporal properties like day of the month, week of the year, and month of the year.

## Cross-Validation & Evaluation
Models are robustly tested using rolling window **Cross-Validation** over several forecast horizons ($h=7$). Performance is measured across multiple standard metrics:
* **Point Metrics**: `MAE`, `MAPE`, `MSE`, `RMSE`, `sMAPE`, and `MASE`.
* **Probabilistic/Interval Metrics**: Continuous Ranked Probability Score (`scaled_crps`) computed utilizing the model's 80% prediction intervals.

## Visualization
The project contains interactive plots for:
* Visualizing historical trends for individual series.
* Comparing predictions and intervals against ground-truth validation data.
* 3x3 Grid multi-metric subplots comparing target models (such as `SARIMA_exog` vs. `SeasonalNaive`).
