# Loan Default Risk Prediction

## Overview
An end-to-end machine learning project that estimates the probability of serious borrower delinquency within two years.

## Dataset
Kaggle - Give Me Some Credit.

Target: `SeriousDlqin2yrs`
- 1: serious delinquency within two years
- 0: no serious delinquency within two years

## Workflow
- Exploratory data analysis
- Data quality assessment
- Missing-value handling
- Credit-risk feature engineering
- Stratified train/validation/test split
- Baseline model comparison
- Cross-validation and hyperparameter tuning
- F2-based threshold selection
- Test evaluation
- Permutation feature importance
- Error analysis
- Model and artifact export

## Project Structure
```text
loan-default-risk-prediction/
├── artifacts/
├── images/
├── notebooks/
├── reports/
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Important Note
This is an educational portfolio project, not a production credit decision system. Real-world lending requires fairness testing, regulatory review, privacy controls, calibration, and independent validation.
