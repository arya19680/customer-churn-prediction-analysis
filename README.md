# 📉 Customer Churn Analysis Using Machine Learning

Predicting which customers are likely to leave a service — and why.

## 🎯 Objective
Build a classification model to identify high-risk churn customers
using the IBM Telco dataset, enabling businesses to take proactive
retention actions.

## 📊 Models Used
| Model | Accuracy | Recall |
|-------|----------|--------|
| Logistic Regression | 75.66% | **83.65%** ✅ |
| Decision Tree | 72.04% | 81.23% |
| Random Forest | 80.34% | 47.45% |

> ✅ **Best Model: Logistic Regression** — highest Recall means
> maximum churners detected, minimizing revenue loss.

## 🗂️ Project Structure
- Data Preprocessing & Encoding
- Exploratory Data Analysis (EDA)
- Classification Modeling
- Feature Importance Analysis
- Business Recommendations

## 💡 Key Insights
- Month-to-month contracts have the highest churn rate
- High monthly charges strongly increase churn risk
- Longer tenure customers are far less likely to churn

## 🛠️ Tech Stack
Python | Pandas | Scikit-learn | Matplotlib | Seaborn

## 📁 Dataset
[IBM Telco Customer Churn](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)
