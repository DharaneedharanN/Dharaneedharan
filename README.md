# Dharaneedharan
# 📈 Stock Price Forecasting with Machine Learning & Time Series

## 📌 Objective
Forecast short-term stock price movements using historical data and machine learning techniques.  
This project focuses on predicting whether the next day’s closing price will move **up or down**.

---

## 📊 Dataset
- **Source:** Yahoo Finance via `yfinance` API  
- **Ticker:** Tesla (TSLA)  
- **Period:** 2015–2024  
- **Features Engineered:** Daily returns, moving averages (5 & 20-day), volatility  

---

## 🛠️ Methods
1. **Exploratory Data Analysis (EDA)**  
   - Price trends, returns distribution, volatility patterns  

2. **Models Implemented**  
   - **ARIMA:** Baseline time-series forecasting  
   - **Random Forest Classifier:** ML model predicting up/down movement  

3. **Evaluation Metrics**  
   - Accuracy score  
   - Confusion matrix  
   - Visual comparison of forecast vs. actual  

---

## 📈 Results
- **Random Forest Accuracy:** XX% (replace with your value)  
- **Key Insight:** Moving averages and volatility were significant predictors  
- **Visualization:**  
![ARIMA Forecast](results/arima_forecast.png)  
![Confusion Matrix](results/confusion_matrix.png)  

---

## 🚀 Next Steps
- Experiment with **LSTM neural networks** for sequence modeling  
- Expand to a portfolio of S&P500 stocks  
- Compare model performance across different time horizons  

---

## 📂 Repository Structure
