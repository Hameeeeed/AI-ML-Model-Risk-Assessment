# AI/ML Model Risk Assessment Framework

### Credit Risk Prediction | Model Validation | Fairness | Explainability | Governance

## 1. Project Overview

This project demonstrates a practical AI/ML Model Risk Assessment Framework using a credit-risk classification dataset.

The objective is to assess a machine learning model beyond predictive accuracy by evaluating data quality, model performance, threshold sensitivity, fairness, explainability, and monitoring controls.

The project simulates how model risk concerns can be identified, documented, and addressed in a financial services environment.

## 2. Business Problem

Financial institutions use machine learning models to support credit-risk assessment. However, inaccurate predictions, poor data quality, biased outcomes, and inadequate monitoring can create significant risks.

This project evaluates a credit-risk classification model and identifies potential model weaknesses through structured testing and risk documentation.

## 3. Dataset

- **Dataset:** German Credit (`credit-g`)
- **Source:** OpenML
- **Records:** 1,000
- **Original predictors:** 20
- **Target variable:** Good / Bad credit classification
- **Problem type:** Binary classification

The target was encoded as:
- `0` – Good credit
- `1` – Bad credit

*Note: This dataset contains historical credit classifications and does not directly represent observed future loan defaults.*

## 4. Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Analysis and implementation |
| Pandas, NumPy | Data processing |
| Scikit-learn | Model development and validation |
| Matplotlib | Visual analysis |
| SHAP | Model explainability |
| Excel | Risk assessment documentation |
| Google Colab | Development environment |

## 5. Project Methodology

### Module 1 — Data Quality Assessment
- Dataset structure and data type analysis
- Missing-value assessment
- Duplicate record checks
- Descriptive statistics
- IQR-based outlier screening
- Identification of potential data-quality concerns

### Module 2 — Model Development
- Train-test split using stratified sampling
- Numerical feature scaling
- Categorical feature encoding
- Logistic Regression classification model
- Scikit-learn preprocessing pipeline

### Module 3 — Model Validation
- Accuracy, precision, recall and F1-score
- Confusion matrix analysis
- ROC-AUC evaluation
- Identification of false negatives and false positives
- Classification threshold sensitivity analysis

### Module 4 — Fairness Assessment
- Applicant segmentation by age group
- Group-level bad-risk recall comparison
- False positive rate comparison
- Identification of potential differences in model performance

### Module 5 — Model Explainability
- SHAP-based feature importance
- SHAP summary and beeswarm analysis
- Examination of feature contributions
- Identification of potentially sensitive or unexpected feature relationships

### Module 6 — Monitoring and Governance
- Model performance baseline
- Proposed monitoring activities
- Data quality and drift monitoring recommendations
- Fairness monitoring recommendations
- Model documentation and governance controls

### Module 7 — Risk Register
- Identification of model risks
- Potential business impact assessment
- Recommended controls
- Consolidated model risk documentation

## 6. Key Findings

### Model Performance

| Metric | Result |
|---|---:|
| Accuracy at 0.50 threshold | 78.00% |
| Precision — Bad Risk | 66.67% |
| Recall — Bad Risk | 53.33% |
| F1-score — Bad Risk | 59.26% |
| ROC-AUC | 0.804 |

### Threshold Sensitivity

An experimental threshold comparison showed:

| Threshold | Accuracy | Bad-risk Recall | Bad-risk F1 |
|---|---:|---:|---:|
| 0.50 | 78.00% | 53.33% | 59.26% |
| 0.40 | 79.00% | 71.67% | 67.20% |
| 0.30 | 75.50% | 81.67% | 66.70% |
| 0.20 | 65.50% | 83.33% | 59.20% |

The 0.40 threshold improved bad-risk recall compared with the default 0.50 threshold, while maintaining similar overall accuracy.

**Validation limitation:** These threshold comparisons were performed on the test set during exploration. The 0.40 threshold is not an approved operating threshold. A separate validation dataset should be used for threshold selection before independent final testing.

### Fairness Assessment

Age-group analysis identified differences in bad-risk recall:

| Age Group | Applicants | Bad-risk Recall |
|---|---:|---:|
| Young (<25) | 39 | 73.7% |
| Middle-aged (25–40) | 97 | 75.0% |
| Older (>40) | 64 | 61.5% |

These results indicate differences requiring further investigation. They do not establish discrimination or regulatory non-compliance.

### Explainability

SHAP analysis identified influential features including:
- Checking account status
- Installment commitment
- Credit history
- Savings status
- Credit amount
- Loan duration

Personal-status-related features also influenced predictions, highlighting the need for sensitive-feature review and appropriate governance controls.

## 7. Project Deliverables

The `reports/` directory contains:

| File | Description |
|---|---|
| `Final_Model_Risk_Assessment.xlsx` | Consolidated risk register and assessment results |
| `SHAP_Feature_Importance.xlsx` | SHAP feature importance results |
| `Model_Monitoring_Governance.xlsx` | Performance baseline and monitoring checklist |
| `age_fairness_assessment.xlsx` | Age-group fairness analysis |

The main Jupyter Notebook contains the complete implementation and analysis.

## 8. Limitations

- The project uses a historical dataset for portfolio demonstration.
- The model is not deployed or used for actual lending decisions.
- Threshold selection requires a separate validation process.
- Fairness analysis is preliminary and limited to age-group comparisons.
- SHAP explanations describe model behaviour, not causal relationships.
- Monitoring activities are proposed controls, not evidence of production monitoring.
- This project is not a formal regulatory model validation.

## 9. Conclusion

This project demonstrates how machine learning models can be assessed from a model risk perspective rather than relying exclusively on predictive performance.

It combines technical model evaluation with fairness analysis, explainability, risk identification, and governance recommendations.

The objective is to develop practical understanding of AI/ML model risk assessment and the controls required to support responsible model use.

---

**Project Category:** AI/ML Model Risk Management | Credit Risk Analytics | Risk and Compliance

**Author:** Mohd Hameed Ahmad
