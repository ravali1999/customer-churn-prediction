# Customer Churn Prediction using Machine Learning

## Overview
An end-to-end machine learning pipeline to predict customer churn for a telecom 
company using the real Telco Customer Churn dataset (7,043 customers). The goal 
is to identify at-risk customers before they leave, enabling targeted retention 
strategies.

## Results
- Best Model: XGBoost — 91% Accuracy | 0.94 ROC-AUC | 0.79 F1-Score
- Benchmarked 4 models: Logistic Regression, Decision Tree, Random Forest, XGBoost
- Customers segmented into High / Medium / Low churn risk groups

## Tech Stack
- Python, Pandas, NumPy
- Scikit-learn (RFE, SMOTE, cross-validation)
- XGBoost
- Matplotlib, Seaborn
- AWS S3 (storage), Tableau (dashboard)

## Project Workflow
1. Exploratory Data Analysis (EDA)
2. Data Cleaning & Feature Engineering
3. Feature Selection using Recursive Feature Elimination (RFE)
4. Class Imbalance handling using SMOTE
5. Model Training & Comparison
6. ROC Curve, Confusion Matrix, Precision-Recall Analysis
7. Feature Importance Interpretation
8. Customer Risk Segmentation

## Dataset
Telco Customer Churn — Kaggle
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Key Business Insights
- Month-to-month contract customers churn 3x more than annual contract customers
- Customers in their first 12 months are the highest churn risk
- Lack of OnlineSecurity and TechSupport are strong churn drivers
- High-spend customers are not necessarily loyal — tenure matters more
