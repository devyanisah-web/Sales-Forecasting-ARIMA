# Sales Forecasting using ARIMA

## 📊 Project Overview

This project focuses on forecasting future sales using historical sales data and time-series analysis.

The project uses an ARIMA (AutoRegressive Integrated Moving Average) model to analyze historical monthly sales patterns and predict future sales.

## 🎯 Project Objective

The main objective of this project is to:

- Analyze historical sales data
- Identify monthly sales trends
- Build a time-series forecasting model
- Predict future sales
- Evaluate the performance of the forecasting model

## 📂 Dataset

The dataset contains sales transaction records covering the period from 2015 to 2018.

The transaction-level sales data was aggregated into monthly total sales to create a time-series dataset for forecasting.

## 🔧 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Google Colab
- Jupyter Notebook

## 🔄 Project Workflow

1. Load the dataset
2. Inspect the dataset
3. Check and prepare the date column
4. Clean and preprocess the data
5. Aggregate sales by month
6. Analyze the monthly sales trend
7. Split the data into training and testing sets
8. Train the ARIMA model
9. Generate sales forecasts
10. Evaluate model performance
11. Compare actual and forecast sales
12. Generate future sales forecasts

## 📈 Exploratory Data Analysis

A monthly sales trend was created to understand changes in sales over time.

The visualization helps identify fluctuations and general patterns in historical sales.

## 🤖 Model Used

### ARIMA (1,1,1)

The ARIMA model was trained using historical monthly sales data.

The model parameters used were:

- **p = 1** — AutoRegressive component
- **d = 1** — Differencing component
- **q = 1** — Moving Average component

## ✂️ Train-Test Split

The monthly sales data was divided into:

- **Training data:** 42 months
- **Testing data:** 6 months

The training data was used to build the ARIMA model, while the testing data was used to evaluate its forecasting performance.

## 📊 Model Evaluation

The model was evaluated using three metrics:

| Metric | Result |
|---|---:|
| MAE | $31,769.88 |
| RMSE | $38,018.13 |
| MAPE | 35.76% |

### Meaning of the Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and forecast sales.
- **RMSE (Root Mean Squared Error):** Measures the magnitude of forecasting errors while giving more weight to larger errors.
- **MAPE (Mean Absolute Percentage Error):** Measures forecasting error as a percentage.

## 🔮 Future Sales Forecast

The trained ARIMA model was used to forecast future sales for:

**January 2019 – June 2019**

The project includes a visualization of the predicted future sales.

## 📊 Visualizations

The project contains:

- Monthly Sales Trend
- Actual vs Forecast Sales
- Future Sales Forecast

## 💡 Key Insights

- Historical sales showed significant month-to-month fluctuations.
- Monthly sales were aggregated to create a suitable time-series dataset.
- The ARIMA model was able to generate forecasts for the testing period.
- Future sales were forecasted for January to June 2019.

## 🏁 Conclusion

This project demonstrates how historical sales data can be analyzed using time-series forecasting.

An ARIMA (1,1,1) model was developed to forecast future monthly sales. The model was evaluated using MAE, RMSE, and MAPE, and the results were visualized using actual-versus-forecast and future forecast charts.

The project provides a basic approach for using time-series forecasting to support data-driven sales planning and decision-making.

## 🚀 Future Scope

The forecasting performance can be further improved by:

- Using more historical data
- Testing seasonal forecasting models such as SARIMA
- Comparing ARIMA with Prophet
- Exploring LSTM-based forecasting
- Including additional business factors such as promotions and seasonality

## 👩‍💻 Author

**Devyani Sah**

B.Tech Computer Science and Engineering