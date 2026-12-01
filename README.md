# Credit Risk & Collections Prioritization

An end-to-end machine learning case study for predicting early delinquency progression in personal loans and prioritizing collections under limited operational capacity.

![Python](https://img.shields.io/badge/Python-ML-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-Classification-orange) ![SHAP](https://img.shields.io/badge/SHAP-Explainability-green)

## Business Problem

A case-study bank faces increasing delinquency and credit losses in its personal loan portfolio. With limited collections capacity, contacting every early-stage delinquent account is inefficient. The objective is to identify TB0 accounts (1–30 days past due) likely to deteriorate to TB1 or worse in the following month, and prioritize intervention based on both predicted risk and outstanding principal.

## Results

| Metric | Reported result |
|---|---:|
| Champion model | Gradient Boosting |
| Held-out ROC-AUC | 0.7880 |
| Mean 5-fold CV ROC-AUC (baseline GBM) | 0.7808 |
| Tuned GBM best CV ROC-AUC | 0.7828 |
| Bad-account capture at 20% capacity | 44.0% |
| Principal exposure capture at 20% capacity | 32.4% |
| Lift over random selection at 20% capacity | 2.20x |

Results are from the saved notebook execution; they describe retrospective ranking performance, not realized collections or loss reductions.

## Data and Target

Six source tables are integrated into an account-month analytical dataset:

- Loan details: outstanding principal, income, DTI, loan purpose and channel.
- March–May loan status: current TB0 population.
- April–June loan status: next-month outcome used to construct the target.
- Historical six-month details: payment, cure and delinquency history.
- Loan ID mapping: links loan and application identifiers.
- Call details: contact attempts, right-party contacts and promises to pay.

The binary target is 1 for progression to TB1–TB6 in the following month and 0 for observed stable or cured accounts. Missing future outcomes require explicit review before production use.

## Methodology

```mermaid
flowchart TD
    A[Six source tables] --> B[Data integration and quality checks]
    B --> C[EDA and feature engineering]
    C --> D[Model training and cross-validation]
    D --> E[Tuned Gradient Boosting]
    E --> F[ROC-AUC, KS, calibration and SHAP]
    E --> G[Predicted deterioration probability]
    G --> H[Risk-weighted principal exposure]
    H --> I[Capacity simulation and priority tiers]
    I --> J[Ranked collections action list]
```

- Missing-value treatment using loan-purpose group medians and business-rule checks.
- Exploratory analysis of repayment history, loan characteristics and contact effectiveness.
- One-hot encoding and removal of future-outcome fields from predictors.
- Comparison of Logistic Regression, Decision Tree, Random Forest and Gradient Boosting.
- Stratified five-fold cross-validation and RandomizedSearchCV hyperparameter tuning.
- Evaluation using ROC-AUC, KS, classification metrics, calibration curves and risk deciles.
- Global and local model interpretation using SHAP summary and waterfall plots.

## Risk-Weighted Prioritization

The framework combines the predicted probability of next-month deterioration with outstanding principal:

**Priority score = P(TB1+ next month) × Outstanding principal**

This is an expected-loss-style proxy, not a fully estimated credit expected loss: it uses deterioration probability rather than default probability, principal as an exposure proxy, and implicitly assumes 100% loss severity.

| Priority tier | Portfolio share | Proposed action |
|---|---:|---|
| Tier 1 — High | Top 20% | Immediate agent contact; field intervention where appropriate |
| Tier 2 — Medium | Next 30% | Automated SMS/IVR and follow-up call |
| Tier 3 — Low | Bottom 50% | Digital reminders and monitoring |

## Capacity-Constrained Strategy

| Portfolio contacted | Future bad accounts captured | Principal exposure captured | Lift vs random |
|---:|---:|---:|---:|
| 10% | 27.8% | 17.3% | 2.78x |
| 20% | 44.0% | 32.4% | 2.20x |
| 30% | 57.5% | 44.5% | 1.92x |
| 40% | 67.8% | 54.2% | 1.69x |

The recommended policy is to re-score monthly and allocate collections resources in descending priority-score order, subject to capacity and applicable customer-contact policies.

## Technology Stack

Python, Jupyter Notebook, pandas, NumPy, SciPy, scikit-learn, SHAP, Matplotlib, Seaborn and openpyxl.

## Suggested Repository Structure

```text
credit-risk-collections-prioritization/
├── README.md
├── requirements.txt
└── collections_prioritization.ipynb
```

The original submission also includes a report, presentation and account-level Excel output. These are not required to run the notebook and should only be shared if authorized and appropriately sanitized.

## Running the Notebook

```bash
python -m venv .venv
```

Activate the environment (`.venv\Scripts\activate` on Windows or `source .venv/bin/activate` on Linux/macOS), then run:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `collections_prioritization.ipynb`. Full execution requires the authorized original workbook, `Case Study Data 2026.xlsx`, in the notebook's working directory, with the six original sheet names. The workbook is not included. The notebook generates `Collections_Prioritization_Output.xlsx` containing ranked accounts, scores, tiers and recommended actions. Do not publish account-level data or generated outputs.

## Limitations and Future Work

- Historical behavior is limited to six months; some income, DTI and contact information is missing.
- Validate using out-of-time and loan-grouped splits to assess temporal generalization and repeated-account leakage.
- Fit preprocessing on training data only and verify feature availability at the actual scoring cutoff.
- Explicitly handle missing next-month outcomes and validate probability calibration on independent data.
- Incorporate recovery-adjusted loss severity, intervention cost and treatment effectiveness.
- Test actual incremental collections benefit through a controlled pilot before deployment.


