# Final Model Evaluation Summary (Role 6)

## Objective
Evaluate the zero-leakage purchase intent pipeline on the strictly chronological **Feb 2020** held-out test set using a single-shot evaluation with the validation-selected threshold frozen.

## Model Comparison & Final Test Results

| Model | Split | PR-AUC (Primary) | ROC-AUC | F1 | Threshold |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Logistic Regression (`log1p`, Baseline) | Validation (Jan 2020) | 0.191 | 0.611 | 0.261 | 0.127 |
| Random Forest (`rf_d18_leaf30`) | Validation (Jan 2020) | **0.225** | 0.642 | **0.285** | 0.148 |
| Random Forest (`rf_d18_leaf30`, Single-Shot) | Test (Feb 2020) | **0.219** | **0.648** | 0.279 | 0.148 *(frozen)* |

## Held-Out Test Confusion Matrix (Feb 2020 — 179,226 Cart Sessions)
- **True Positives (TP):** 10,897
- **True Negatives (TN):** 111,997
- **False Positives (FP):** 45,018
- **False Negatives (FN):** 11,314
- **Overall Accuracy:** 68.57%

## Deployment Integrity
- Serialized artifact (`backend/models/model.joblib`, ~44.4 MB) served via FastAPI `/api/predict`.
- Zero post-cart leakage enforced across feature engineering, replay API, and live What-If simulator.
