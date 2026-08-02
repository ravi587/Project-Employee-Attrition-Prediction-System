# Project-Employee-Attrition-Prediction-System
Machine Learning project that predicts employee attrition using Logistic Regression, Decision Tree, and Random Forest. Includes data preprocessing, feature engineering, model evaluation, and business insights for HR retention strategies.


# Employee Attrition Prediction System

## Overview

This project predicts whether an employee is likely to leave an organization using Machine Learning techniques. The system helps HR departments identify employees at risk of attrition so they can take proactive retention measures.

---

## Business Problem

Employee attrition leads to increased recruitment costs, productivity loss, and knowledge gaps. This project aims to predict employee attrition based on employee demographics, job role, salary, satisfaction, work-life balance, and other HR attributes.

---

## Dataset

- Dataset: IBM HR Employee Attrition
- Records: 1,470
- Features: 35
- Target Variable: Attrition (Yes/No)

---

## Project Workflow

1. Data Understanding
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Development
6. Model Evaluation
7. Business Insights
8. Conclusion

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest

---

## Data Preprocessing

- Removed identifier columns
- Removed constant columns
- One-Hot Encoding
- Outlier Removal (IQR)
- Feature Scaling (StandardScaler)
- Train-Test Split (80:20)

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|----------|-----------|---------|----------|
| Logistic Regression | 86.54% | 70.59% | 42.86% | 53.33% |
| Decision Tree | 73.72% | 30.30% | 35.71% | 32.79% |
| Random Forest | 86.54% | 88.89% | 28.57% | 43.24% |

**Best Model:** Logistic Regression

---

## Key Business Insights

- Employees working overtime are more likely to leave.
- Business travel significantly impacts attrition.
- Long promotion gaps increase attrition risk.
- Better work-life balance improves employee retention.
- Stock options reduce attrition.



## Author
Ravindra Pawar
