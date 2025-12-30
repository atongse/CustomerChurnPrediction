# 📊 Customer Churn Prediction App (Streamlit)

This project is a Customer Churn Prediction web application built using Streamlit and a trained Logistic Regression model.  
The app predicts whether a customer is likely to churn based on their service and account details.

---

## 🚀 Features
- Interactive Streamlit web app
- Uses a pre-trained machine learning model
- Categorical features encoded using LabelEncoder
- Displays churn prediction and probability

---

## 🧠 Model Details
- Model Type: Logistic Regression
- Model File:
  Deeplearning_project/Customer-churn/teleco_churn_log_reg.pkl
- Target Variable: Customer Churn (Yes / No)

---

## 📂 Project Structure
Customer-churn/
│
├── app.py
├── teleco_churn_log_reg.pkl
├── requirements.txt
└── README.md



---

## 📥 Input Features
- Gender  
- SeniorCitizen  
- Partner  
- Dependents  
- Tenure  
- PhoneService  
- MultipleLines  
- InternetService  
- OnlineSecurity  
- OnlineBackup  
- DeviceProtection  
- TechSupport  
- StreamingTV  
- StreamingMovies  
- Contract  
- PaperlessBilling  
- PaymentMethod  
- MonthlyCharges  

---

## 🛠️ Installation

### Create virtual environment (optional)
```bash
python -m venv venv
source venv/bin/activate     # Linux / Mac
venv\Scripts\activate        # Windows
