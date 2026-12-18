# Data Mining with R — End-to-End Portfolio

A collection of four end-to-end data mining and machine learning projects developed in **R** using the **tidymodels** ecosystem and **R Markdown**. Each project covers a distinct problem domain—from binary classification and regression to time series forecasting and messy real-world data cleaning.

**Course:** Data Mining with R (F-1.DMR)  
**Institution:** Politechnika Krakowska (Cracow University of Technology)  
**Tech Stack:** R • tidymodels • recipes • tidyverse • R Markdown

---

## Projects Overview

| # | Project | Domain | Key Methods | Highlight Result |
|---|---------|--------|-------------|------------------|
| 01 | **Hotel Booking Cancellation** | Binary Classification | recipes, Cross-Validation, Model Comparison | [Best Model — e.g., ROC AUC: 0.XX] |
| 02 | **Ames Housing Price Prediction** | Regression | Feature Engineering, Regularized/Tree Models | [Best Model — e.g., RMSE: $XX,XXX] |
| 03 | **Time Series Forecasting** | Time Series | Decomposition, Resampling, Forecasting Models | [Best Model — e.g., MAPE/RMSE: X.XX] |
| 04 | **Messy Data Cleaning & Advanced Regression** | Data Wrangling & Regression | Imputation, Outlier Handling, Tuning | [Best Model — e.g., R2: 0.XX] |

---

## Project Details

### 1. Hotel Booking Cancellation Prediction
* **Objective:** Predict whether a hotel booking will be canceled based on reservation, customer, and seasonal features.
* **Approach:** Built reproducible preprocessing pipelines using recipes, applied stratified cross-validation, and compared multiple classification algorithms.
* **Files:** [01-hotel-classification/](./01-hotel-classification) • [View HTML Report](./01-hotel-classification/report.html)

### 2. Ames Housing Price Regression
* **Objective:** Estimate residential property sale prices using the modeldata::ames dataset.
* **Approach:** Handled skewed numerical predictors, categorical encoding, and evaluated linear and tree-based regression models via resampling.
* **Files:** [02-ames-regression/](./02-ames-regression) • [View HTML Report](./02-ames-regression/report.html)

### 3. Time Series Forecasting
* **Objective:** Analyze temporal patterns, seasonality, and trend components to generate out-of-sample forecasts.
* **Approach:** Performed exploratory time series diagnostics, train/test temporal splits, and accuracy comparison across forecasting baselines and models.
* **Files:** [03-time-series/](./03-time-series) • [View HTML Report](./03-time-series/report.html)

### 4. Messy Data Cleaning & Advanced Regression
* **Objective:** Transform raw, inconsistent, and incomplete data into a modeling-ready dataset for advanced regression.
* **Approach:** Systematically resolved missing values, inconsistent formatting, and outliers prior to building and tuning predictive workflows.
* **Files:** [04-messy-data-regression/](./04-messy-data-regression) • [View HTML Report](./04-messy-data-regression/report.html)

---

## Author

**Yunus Emre Acar**  
GitHub: [https://github.com/Yuns3mre](https://github.com/Yuns3mre)
