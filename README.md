# 📊 Bank Customer Churn Prediction — Exploratory Data Analysis

## 🧾 Overview
Customer churn is a critical challenge for banks, as acquiring new customers is significantly more costly than retaining existing ones. This project performs a comprehensive **Exploratory Data Analysis (EDA)** on a dataset of **10,000 bank customers** to uncover behavioral patterns, demographic trends, and financial attributes that drive churn.

The analysis transforms raw data into actionable business insights that can support data-driven retention strategies — and lays a strong foundation for future predictive modeling.

---

## 📁 Project Structure
```
Bank-Customer-Churn-Prediction/
│
├── Bank Customer Churn Prediction - EDA.ipynb       # Main EDA notebook
├── Bank Customer Churn Prediction - Summary.ipynb   # Model comparison summary
├── Bank customer churn prediction/
│   ├── LR_Modelling.ipynb          # Logistic Regression
│   ├── DT_Modelling.ipynb          # Decision Tree
│   ├── RF_Modelling.ipynb          # Random Forest
│   ├── KNN_Modelling.ipynb         # K-Nearest Neighbors
│   ├── SVM Modelling.ipynb         # Support Vector Machine
│   ├── SVM Model-SMOTE-Impact.ipynb
│   ├── XGBoost Modelling.ipynb
│   └── Deep Learning Modelling.ipynb
├── Churn_Modelling.csv             # Raw dataset
└── analytical_base_table.csv       # Processed dataset for modeling
```

---

## 📊 Dataset
- **Source:** Kaggle — Bank Customer Churn Dataset
- **Size:** 10,000 rows × 14 columns
- **Target Variable:** `Exited` (1 = Churned, 0 = Retained)
- **Zero null values** across all records

| Feature | Description |
|---|---|
| CreditScore | Customer's credit score |
| Geography | Country of residence (France, Germany, Spain) |
| Gender | Male / Female |
| Age | Customer age |
| Tenure | Years with the bank |
| Balance | Account balance |
| NumOfProducts | Number of bank products used |
| HasCrCard | Owns a credit card (0/1) |
| IsActiveMember | Active bank member (0/1) |
| EstimatedSalary | Estimated annual salary |

---

## 🔍 Key Findings

- **20.37%** of customers churned, representing a significant revenue risk
- **Female customers** churned at a higher rate (**25.07%**) compared to males (**16.46%**)
- **German customers** had the highest churn rate at **32.44%** — nearly double France (16.15%) and Spain (16.67%)
- **Age** showed the strongest positive correlation with churn (**r = 0.285**)
- **Account balance** also positively correlated with churn (**r = 0.119**), indicating higher-balance customers are at greater risk

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Pandas](https://img.shields.io/badge/Pandas-EDA-green) ![NumPy](https://img.shields.io/badge/NumPy-Analysis-lightgrey) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange) ![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-teal)

---

## 🚀 Future Work
- Extend the analysis into full predictive modeling using the prepared Analytical Base Table
- Compare model performance across Logistic Regression, Random Forest, XGBoost, KNN, SVM, and Deep Learning
- Apply SMOTE to handle class imbalance and improve recall on minority churn class
- Deploy the best-performing model as a real-time churn prediction API

---

## 👤 Author
**Saksham Vaidya**
[GitHub](https://github.com/Sakshamvaidya03) · [LinkedIn](#)
