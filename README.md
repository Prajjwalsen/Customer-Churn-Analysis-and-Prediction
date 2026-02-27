# 📊 Customer Churn Analysis & Prediction

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikit-learn)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)](https://jupyter.org/)
[![Status](https://img.shields.io/badge/Project-Completed-success)]()

---

## 📌 Project Overview

Customer churn is a major challenge in the telecom industry.  
This project performs an **end-to-end data science workflow** to:

- Analyze churn patterns
- Identify high-risk customers
- Build predictive machine learning models
- Provide actionable business recommendations

The objective is to help telecom businesses reduce churn and improve customer retention through data-driven decision making.

---

## 🎯 Problem Statement

Telecom companies experience significant revenue loss due to customer attrition.  
The goal of this project is to:

1. Understand factors influencing churn  
2. Predict whether a customer will churn  
3. Segment high-risk customers  
4. Suggest retention strategies  

Dataset Size: **7043 customers**

---

## 🗂️ Project Structure

```
Customer-Churn-Analysis-and-Prediction/
│
├── Task 1 Data Preparation.ipynb
├── Task 2 EDA.ipynb
├── Task 3 Churn Prediction Model.ipynb
├── Task 4 Business Recommendations.ipynb
│
├── Telco_Customer_Churn_Dataset.csv
├── X_train.csv
├── X_test.csv
├── y_train.csv
├── y_test.csv
│
└── README.md
```

---

# 📊 Task Breakdown

---

## 🧹 Task 1 — Data Preparation

This stage focused on preparing clean and model-ready data.

### Steps Performed:

- Loaded dataset using Pandas
- Removed unnecessary columns (`customerID`)
- Converted `TotalCharges` to numeric format
- Handled missing values
- Encoded categorical variables using One-Hot Encoding
- Split dataset into training (80%) and testing (20%)

### Output:

- Processed feature matrix
- Target variable separation
- Training and testing datasets saved for modeling

---

## 📈 Task 2 — Exploratory Data Analysis (EDA)

EDA was conducted to uncover patterns and relationships influencing churn.

### Analysis Conducted:

- Overall churn rate calculation
- Churn distribution across gender
- Contract type vs churn comparison
- Payment method vs churn analysis
- Tenure distribution analysis
- Monthly charges impact study

### Key Insights:

- Customers with **month-to-month contracts** show highest churn.
- Customers paying via **electronic check** churn more frequently.
- **Low tenure customers** are at high risk.
- Higher monthly charges correlate with increased churn probability.

These findings guided model development and business recommendations.

---

## 🤖 Task 3 — Churn Prediction Model

Machine learning models were built to predict customer churn.

### Models Implemented:

- Logistic Regression
- Decision Tree Classifier

### Model Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve
- AUC Score

Hyperparameter tuning was performed using GridSearchCV to improve model performance.

---

## 💼 Task 4 — Business Recommendations

Based on data analysis and model insights, the following strategies were proposed:

1. Encourage long-term contracts through discount incentives.
2. Promote auto-payment methods to reduce churn from electronic check users.
3. Implement onboarding retention strategies for customers within first 3 months.
4. Offer loyalty benefits to high monthly charge customers.
5. Develop targeted retention campaigns for high-value segments.

Revenue loss due to churn was estimated using tenure and billing data.

---

## 📊 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook
- Git & GitHub

---

## 🚀 How to Run the Project

Clone the repository:

```
git clone https://github.com/Prajjwalsen/Customer-Churn-Analysis-and-Prediction.git
cd Customer-Churn-Analysis-and-Prediction
```

Open notebooks using:

- Jupyter Notebook
- VS Code

Run each notebook sequentially.

---

## 📌 Conclusion

This project demonstrates a complete data science lifecycle:

- Data Cleaning
- Pattern Analysis
- Predictive Modeling
- Business Strategy Formulation

The results highlight that contract type, tenure, and payment behavior are strong indicators of customer churn.

The approach used in this project can be applied to other retention-focused business problems.

---

