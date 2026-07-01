# ❤️ Heart Disease Prediction App

A simple Machine Learning web application built using **Python**, **Streamlit**, and **Scikit-learn** that predicts whether a person is at **high** or **low risk of heart disease** based on health-related information.

## 🚀 Features

- Predicts heart disease risk using a trained KNN model.
- Simple and interactive Streamlit interface.
- Accepts multiple health parameters as input.
- Displays prediction as:
  - ✅ Low Risk of Heart Disease
  - ⚠️ High Risk of Heart Disease

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- Scikit-learn
- Joblib

## 📂 Project Structure

```
Heart-Disease-Prediction/
│── app.py
│── KNN_heart.pkl
│── scaler_heart.pkl
│── columns_heart.pkl
│── README.md
```

## 📊 Input Parameters

The application uses the following inputs:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- Oldpeak
- ST Slope

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Navigate to the project folder

```bash
cd your-repository-name
```

### 3. Install dependencies

```bash
pip install streamlit pandas scikit-learn joblib
```

### 4. Run the application

```bash
streamlit run app.py
```

## 📌 Model

The prediction model is built using the **K-Nearest Neighbors (KNN)** algorithm. The trained model, scaler, and feature columns are stored using Joblib.

## 📷 Output

The application predicts:

- ✅ Low Risk of Heart Disease
- ⚠️ High Risk of Heart Disease

based on the user's health information.
]
