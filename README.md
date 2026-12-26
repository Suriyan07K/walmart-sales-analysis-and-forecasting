# Walmart Sales Analysis and Forecasting

## Project Overview

This project focuses on analyzing Walmart's historical weekly sales data to identify sales patterns, understand the impact of external factors, and forecast weekly sales for the next 12 weeks across 45 Walmart stores.

The project uses Exploratory Data Analysis (EDA), Statistical Analysis, Business Insights, Time Series Forecasting, and Machine Learning techniques.

## Problem Statement

The main objectives of this project are:

1. Perform statistical analysis and Exploratory Data Analysis (EDA).
2. Identify and analyze outliers in the dataset.
3. Understand the relationship between weekly sales and external factors.
4. Identify seasonal sales patterns and top-performing stores.
5. Forecast sales for each store for the next 12 weeks.
6. Compare Time Series and Machine Learning forecasting approaches.

## Dataset Information

**Dataset:** Walmart DataSet.csv

| Attribute | Description |
|---|---|
| Store | Store identification number |
| Date | Weekly sales date |
| Weekly_Sales | Weekly sales revenue |
| Holiday_Flag | Indicates holiday week |
| Temperature | Temperature during the week |
| Fuel_Price | Fuel price |
| CPI | Consumer Price Index |
| Unemployment | Unemployment rate |

**Dataset Summary:**

- Total Records: 6,435
- Total Columns: 8
- Number of Stores: 45
- Records per Store: 143
- Date Range: February 2010 – October 2012
- Missing Values: 0
- Duplicate Records: 0

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Google Colab
- Git and GitHub

## Project Workflow

### Phase 1 – Data Loading and Understanding

- Imported the Walmart dataset.
- Examined dataset dimensions and data types.
- Identified missing values and duplicate records.
- Analyzed the distribution of stores and weekly sales.

### Phase 2 – Data Cleaning and Preprocessing

- Converted Date into datetime format.
- Checked missing values and duplicate records.
- Validated numerical and categorical columns.
- Sorted records by Store and Date.
- Prepared the cleaned dataset for analysis and modeling.

### Phase 3 – Statistical Analysis

- Calculated mean, median, mode, variance, and standard deviation.
- Performed store-wise statistical analysis.
- Examined correlations between weekly sales and external variables.
- Analyzed relationships between sales, unemployment, temperature, and CPI.

### Phase 4 – Exploratory Data Analysis (EDA)

- Analyzed store-wise sales performance.
- Identified top and bottom-performing stores.
- Examined monthly and yearly sales trends.
- Investigated seasonal sales patterns.
- Analyzed holiday and non-holiday sales.
- Visualized relationships between sales and external factors.

### Phase 5 – Outlier Analysis

- Applied the Interquartile Range (IQR) method.
- Identified outliers in Weekly_Sales, Temperature, Fuel_Price, CPI, and Unemployment.
- Investigated store-wise unemployment outliers.
- Retained genuine observations rather than removing valid seasonal sales peaks.

### Phase 6 – Business Insights

Analyzed the following business questions:

1. Are weekly sales affected by unemployment? Which stores are most affected?
2. Is there a seasonal sales trend? During which periods do sales increase?
3. Does temperature affect weekly sales?
4. How does CPI influence weekly sales across stores?
5. Which stores perform best historically?
6. Which store performs worst, and what is the difference between the highest and lowest-performing stores?

### Phase 7 – Predictive Modeling and Sales Forecasting

Two independent forecasting approaches were implemented.

#### 1. Time Series Forecasting

Models:
- ARIMA (AutoRegressive Integrated Moving Average)
- SARIMA (Seasonal AutoRegressive Integrated Moving Average)

Approach:
- Used historical weekly sales for individual stores.
- Split the historical data chronologically into training and testing datasets.
- Evaluated models using MAE and RMSE.
- Compared ARIMA and SARIMA performance.
- Selected the better-performing model for each store.
- Forecasted the next 12 weeks of sales.

#### 2. Random Forest Regression

Algorithm:
- Random Forest Regressor

Input Features:
- Store
- Holiday_Flag
- Temperature
- Fuel_Price
- CPI
- Unemployment
- Year
- Month
- Week

Target Variable:
- Weekly_Sales

Approach:
- Extracted calendar features from the Date column.
- Split historical records into training and testing datasets.
- Trained the Random Forest Regression model.
- Evaluated model performance using MAE, RMSE, and R².
- Generated future sales predictions for all 45 stores.

**Random Forest Evaluation Results:**

| Metric | Result |
|---|---:|
| MAE | 60,311.69 |
| RMSE | 109,562.73 |
| R² Score | 0.9567 |

The model achieved an R² score of approximately 95.67% on the test dataset.

**Note:** Future Random Forest predictions use assumptions for future economic variables, based on the latest available observations. This is a regression-based forecasting approach and is separate from the ARIMA and SARIMA models.

## Forecasting Output

The forecasting objective is to generate:

- 45 Walmart stores.
- 12 future weeks per store.
- 540 total forecast records.

Forecast results are saved as CSV files for further analysis and visualization.

## Project Deliverables

- Cleaned Walmart dataset.
- Statistical analysis and EDA visualizations.
- Outlier analysis.
- Business insights.
- ARIMA and SARIMA evaluation results.
- Random Forest evaluation results.
- 12-week sales forecast for all 45 stores.
- Forecast comparison visualizations.

## Key Learnings

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Statistical analysis and correlation.
- Outlier detection using IQR.
- Business interpretation of sales patterns.
- Time Series Forecasting using ARIMA and SARIMA.
- Machine Learning using Random Forest Regression.
- Model evaluation and performance comparison.
- Data visualization and business reporting.

## Future Improvements

- Experiment with additional forecasting algorithms.
- Perform hyperparameter tuning.
- Incorporate future economic indicators.
- Improve holiday-related forecasting.
- Compare models using consistent pooled evaluation metrics.
- Develop an interactive sales forecasting dashboard.

## Author

Suriyan K Advanced Data Science & AI

---

*This project demonstrates the application of data analytics, statistical techniques, machine learning, and forecasting methods to retail sales data.*
