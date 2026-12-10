# Loan Default Risk Prediction - Final Project Report

## Objective
Estimate the probability of serious borrower delinquency within two years.

## Dataset
- Source file: cs-training.csv
- Rows after duplicate removal: 149,391
- Engineered features: 18
- Overall positive class rate: 6.6999%

## Modeling
- Stratified train/validation/test split.
- Median imputation and standard scaling within a pipeline.
- Baseline model selected by validation PR-AUC: Hist Gradient Boosting.
- Final tuned estimator: HistGradientBoostingClassifier.
- Hyperparameter search used stratified 5-fold cross-validation on training data.
- Classification threshold selected on validation data by maximizing F2-score.

## Test Metrics
- ROC_AUC: 0.863322
- PR_AUC: 0.398665
- Precision: 0.309390
- Recall: 0.625583
- F1: 0.414021
- F2: 0.519416
- Accuracy: 0.881387
- threshold: 0.125000
- test_rows: 22409
- test_positive_cases: 1501

## Best Hyperparameters
```json
{
  "model__max_leaf_nodes": 15,
  "model__max_iter": 250,
  "model__learning_rate": 0.05,
  "model__l2_regularization": 0.0
}
```

## Important Limitations
- This is an educational portfolio model, not a production credit decision system.
- Test performance depends on the supplied dataset and random split.
- Predictive associations do not establish causation.
- Fairness, legal compliance, explainability, calibration, and independent validation are required before any real-world use.

## Reproducibility
- Random state: 42
- Model: artifacts/loan_default_risk_model.joblib
- Metrics: artifacts/final_model_metrics.json
- Metadata: artifacts/experiment_metadata.json