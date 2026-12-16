# Chronological Validation

This folder contains the artifacts generated during chronological validation of the Customer Intelligence & Purchase Behavior Prediction project.

## Files Included

| File | Description |
|---|---|
| customer_predictions.csv | Customer-level predictions and recommendations |
| validation_audit.csv | Actual validation outcomes and predicted results |
| model_comparison.csv | Model performance comparison |
| logistic_regression_model.pkl | Trained Logistic Regression model |
| random_forest_model.pkl | Trained Random Forest model |
| scaler.pkl | Feature scaling object |
| model_features.pkl | Model input feature names |

## Validation Methodology

- Training history cutoff: March 31, 2011
- Validation history cutoff: June 30, 2011
- Prediction horizon: 90 days
- Validation period: July 1 – September 28, 2011

The models were evaluated on a later time period to assess their ability to predict future customer purchasing behavior.
