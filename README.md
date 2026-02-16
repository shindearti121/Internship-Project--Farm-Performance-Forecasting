# 🌾 End-to-End Farm Performance Scoring, Demand Forecasting & Price Prediction

## 📌 Project Overview
This project is an end-to-end Machine Learning solution designed to analyze agricultural farm data and generate actionable insights. The system evaluates **farm performance**, **forecasts future demand**, and **predicts crop prices** using historical data and advanced ML models.

The project follows a complete ML lifecycle including **problem understanding, data preprocessing, exploratory data analysis (EDA), feature engineering, model building, evaluation, model saving, and future deployment readiness**.

---

## 🎯 Objectives
- Classify farms based on performance (Good / Average / Poor)
- Forecast future crop demand using Machine Learning
- Predict crop prices using regression models
- Design system flow using UML diagrams
- Build a reusable and deployment-ready ML pipeline

---

## 🧩 Problem Statement
Farmers and agri-businesses often struggle to:
- Measure farm productivity objectively
- Anticipate future demand
- Predict crop prices accurately

This project solves these problems using **Machine Learning and Time-Series-based features**, enabling data-driven decision-making.

---

## 🗂️ Project Structure

---

## 📊 Dataset Description
The dataset contains farm-level information such as:
- Crop type
- Cultivation area
- Yield
- Cost of production
- Selling price
- Demand
- Date / season details

📌 **Source:** Client-provided dataset (`CLOLINE_Client_Project_Data.xlsx`)

---

## 🛠️ Technologies & Tools Used
- **Programming Language:** Python
- **Environment:** Jupyter Notebook (Windows)
- **Libraries:**
  - Pandas, NumPy
  - Matplotlib, Seaborn
  - Scikit-learn
  - XGBoost
  - Joblib
- **Design:** UML (Use Case & Sequence Diagrams)

---

## 🤖 Machine Learning Models

### 1️⃣ Farm Performance Scoring
- **Type:** Classification
- **Model:** Random Forest Classifier
- **Output:** Good / Average / Poor
- **Evaluation:** Classification Report (Precision, Recall, F1-score)

---

### 2️⃣ Demand Forecasting
- **Type:** Time Series Forecasting
- **Model:** ARIMA (AutoRegressive Integrated Moving Average)
- **Features Used:**
  - Historical demand values
  - Differencing to ensure stationarity
- **Evaluation Metrics:**
  - MAE
  - RMSE
     
---

### 3️⃣ Price Prediction
- **Type:** Regression
- **Model:** Linear Regression
- **Evaluation Metrics:**
  - RMSE
  - R² Score

---

## 📐 UML Design
- **Use Case Diagram:** Represents user interaction with the system
- **Sequence Diagram:** Shows data flow from input to prediction

These diagrams help visualize the system architecture and workflow.

---

## 💾 Model Persistence
All trained models are saved using `joblib` for reuse and deployment:
- `farm_performance.pkl`
- `price_model.pkl`

---

## 🚀 How to Run the Project

1. Clone the repository
```bash
git clone <repository_url>

