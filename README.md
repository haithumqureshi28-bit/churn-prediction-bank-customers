# 🏦 Customer Churn Prediction (Bank Customers)

## 📌 Project Overview
This project predicts whether a bank customer is likely to leave (churn) or stay.  
It uses machine learning models trained on customer data such as age, balance, credit score, and geography.

---

## 🎯 Objective
To build a classification model that can:
- Identify customers likely to churn
- Help banks take preventive actions

---

## 📊 Dataset
- Dataset: Churn Modelling Dataset
- Source: Kaggle
- Features include:
  - Credit Score
  - Geography
  - Gender
  - Age
  - Balance
  - Number of Products
  - Has Credit Card
  - Is Active Member
  - Estimated Salary

Target:
- Exited (1 = Churned, 0 = Not Churned)

---

## ⚙️ Steps Performed

### 1. Data Cleaning
- Removed unnecessary columns (RowNumber, CustomerId, Surname)
- Checked missing values

### 2. Encoding
- Label Encoding used for Gender
- One-Hot Encoding used for Geography

### 3. Model Training
- Train-Test Split applied
- Model used: Random Forest Classifier

### 4. Evaluation
- Accuracy Score
- Confusion Matrix

### 5. Feature Importance
- Identified most important factors affecting churn

---

## 🧠 Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn
