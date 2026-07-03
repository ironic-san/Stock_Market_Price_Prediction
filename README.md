# 📈 Stock Market Closing Price Prediction using Machine Learning

## 📌 Overview

This project demonstrates a complete **end-to-end machine learning workflow** for predicting stock market closing prices using historical stock data.

The objective of this project is to apply fundamental data science and machine learning concepts, including data preprocessing, exploratory data analysis (EDA), feature engineering, hyperparameter tuning, model evaluation, and prediction.

> **Note:** This project was developed for learning purposes to demonstrate the complete machine learning pipeline and is **not intended for real-world financial forecasting or investment decisions.**

---

## 🎯 Objectives

- Understand and prepare raw stock market data.
- Perform data cleaning and preprocessing.
- Explore the dataset using visualization techniques.
- Train and validate multiple machine learning models.
- Compare model performance using evaluation metrics.
- Select the best-performing model for stock price prediction.

---

## 📂 Dataset

The dataset consists of historical stock market records containing the following attributes:

- Date
- Open Price
- High Price
- Low Price
- Closing Price
- Trading Volume

---

## 🛠 Data Preparation

The following preprocessing steps were performed:

- Data Understanding
- Dataset Merging
- Duplicate Record Check
- Datatype Assessment and Conversion
- Date Validation and Chronological Sorting
- Missing Value Analysis
- Missing Value Treatment using Linear Interpolation
- Logical Validation of Stock Prices
- Non-Trading Day Detection and Removal
- Outlier Detection and Investigation

---

## 📊 Exploratory Data Analysis

The following visualizations were created:

- Closing Price Trend
- Trading Volume Trend
- Distribution of Closing Prices
- Correlation Heatmap

---

## 🤖 Machine Learning Models

The following regression models were implemented and compared:

- Decision Tree Regressor
- Random Forest Regressor

Hyperparameter tuning was performed using Mean Absolute Error (MAE) to identify the optimal model configuration.

---

## 📈 Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Final Model Performance

| Model | MAE | RMSE | R² Score |
|------|------:|------:|------:|
| Decision Tree | 15.49 | 26.79 | 0.9912 |
| Random Forest | **10.30** | **16.58** | **0.9966** |

The **Random Forest Regressor** achieved the best performance and was selected as the final model.

---

## 🧰 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📁 Repository Structure

```

Stock-Market-Price-Prediction/
│
├── Stock_Market_Prediction.ipynb
├── README.md
├── requirements.txt
│
└── data/
├── stock_prices.csv
└── stock_volume.csv

```

---

## 🚀 Future Improvements

- Feature Engineering
- Time Series Forecasting (ARIMA / LSTM)
- XGBoost Regressor
- Hyperparameter Optimization using GridSearchCV
- Real-Time Stock Price Prediction

---

## 👨‍💻 Author

**Sanjeev Prasad**

Computer Science Engineering Student

Interested in **Machine Learning**, **Artificial Intelligence**, and **Geospatial AI**.