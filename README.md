Credit Risk Assessment using Machine Learning
 Project Overview

This project builds an end-to-end credit risk assessment system using machine learning. The model predicts the probability of loan default and supports loan approval decisions based on business risk thresholds.

 Dataset

Public credit risk dataset

32,581 customer records

Includes demographic, financial, and credit history features

Tools & Technologies

Python

Pandas, NumPy

Scikit-learn

Matplotlib & Seaborn

 Key Steps

Data cleaning & missing value handling

Exploratory Data Analysis (EDA)

Feature encoding & scaling

Logistic Regression model

Threshold tuning for risk control

Model evaluation using Precision, Recall, ROC-AUC

Model Performance

ROC-AUC Score: 0.85

Strong recall for defaulters

Business-oriented decision thresholds

 Business Interpretation

The model outputs a Probability of Default (PD), which is mapped to:

Approve

Manual Review

Reject

This mirrors real-world banking credit scoring systems.

 How to Run
pip install -r requirements.txt

Open the notebook:

notebooks/credit_risk_model.ipynb