# Fraud Detection using Machine Learning

## Overview
This project builds a machine learning model to detect fraudulent financial transactions using historical transaction data.

A Logistic Regression model was trained after performing data cleaning, feature encoding, and proper train-test splitting.

## Dataset
- Public financial transaction dataset
- Large-scale dataset (~6 million rows)
- A random sample of 200,000 rows was used for efficient computation

## Steps Performed
- Data cleaning and preprocessing
- Removal of irrelevant identifier columns
- One-hot encoding of categorical variables
- Train-test split with stratification
- Logistic Regression model training
- Evaluation using Confusion Matrix and ROC-AUC

## Model Performance
- ROC-AUC Score: **0.97**
- Very low false positive rate
- Reasonable fraud recall considering class imbalance

## Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Use Case
This model can assist financial institutions in proactively identifying suspicious transactions and reducing fraud risk.
