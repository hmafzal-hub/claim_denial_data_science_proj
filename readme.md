# Denial Risk Prediction and Root Cause Modeling

**Goal:** Predict claim denial risk early and explain *why* denials happen, so the business can act before problems occur.

This project uses CMS SynPUF claims data to build interpretable models that rank claims by denial risk and quantify the tradeoff between catching denials and review workload.

---

## Why This Project Matters

Claim denials are:
- costly to rework
- operationally disruptive
- often predictable *before* submission

This project demonstrates how data science can be used not just to predict outcomes, but to **support proactive decision-making** under real operational constraints.

---

## Data

CMS Synthetic Public Use Files (SynPUF):
- Beneficiary Summary
- Inpatient Claims
- Outpatient Claims

Cleaned and standardized into Parquet files:
- `beneficiary_summary_clean.parquet`
- `inpatient_claims_clean.parquet`
- `outpatient_claims_clean.parquet`

---

## Problem Definition

**Target:** Claim denial  
Since SynPUF has no explicit denial flag:

- A claim is labeled **Denied = 1** if `CLM_PMT_AMT == 0`
- Otherwise **Paid = 0**

This is a standard proxy used in claims analytics.

---

## Modeling Strategy

### Unit of Prediction
- One row = one claim
- Output = probability the claim will be denied

### Claim Segmentation
Models were built for:
- Combined claims
- Inpatient-only (IP)
- Outpatient-only (OP)

IP and OP were separated due to different denial dynamics and workflows.

---

## Features Used

**Claim Context**
- Claim duration
- Length of stay (IP)
- Primary payer payment

**Provider History**
- Past claim volume
- Historical denial rate  
  (computed using only prior claims to avoid leakage)

**Beneficiary Context**
- Age at claim
- Chronic conditions
- Coverage months (Part A / Part B)

**Categorical**
- Provider ID
- DRG (IP)
- Demographics

---

## Model

- Logistic Regression (class-weighted)
- Chosen for:
  - interpretability
  - stability on imbalanced data
  - clear explanation to non-technical stakeholders

---

## Evaluation (What Actually Matters)

Accuracy is misleading due to class imbalance (~3–4% denials).

Instead, models are evaluated by **review capacity**:
- Top 1% highest-risk claims
- Top 5%
- Top 10%

Metrics reported:
- Recall for denied claims
- Precision (review efficiency)
- Review volume

This mirrors real operational decision-making.

---

## Key Findings

### Inpatient Claims
- Stronger predictive signal
- Provider history and DRG are major drivers
- Meaningful denial capture at realistic review volumes

### Outpatient Claims
- Much weaker predictive signal
- Recall increases roughly linearly with review rate
- Suggests OP denials are driven by coding and administrative factors not present in SynPUF

This distinction is a central insight of the project.

---

## Business Framing

The model is designed to:
- prioritize claims for early review
- reduce rework and resubmissions
- support human decision-making (not automate denials)

---

## Project Structure

    ├── data/
    │ ├── beneficiary_summary_clean.parquet
    │ ├── inpatient_claims_clean.parquet
    │ └── outpatient_claims_clean.parquet
    │
    ├── notebooks/
    │ ├── 01_data_cleaning.ipynb
    │ ├── 02_feature_engineering.ipynb
    │ ├── 03_ip_modeling.ipynb
    │ ├── 04_op_modeling.ipynb
    │
    ├── outputs/
    │ ├── ip_threshold_results.txt
    │ ├── op_threshold_results.txt
    │
    ├── README.md
---
## Results & Insights

### Overview

Models were evaluated using a **review-capacity framework** rather than raw accuracy, reflecting how denial risk models are used in practice. Performance is reported at different review thresholds (top 1%, 5%, and 10% highest-risk claims), highlighting the tradeoff between denial capture and operational workload.

Denials are rare in both datasets (≈3–4%), making accuracy an inappropriate metric. Instead, results focus on **recall and precision for denied claims**.

---

### Inpatient (IP) Claims: Strong and Actionable Signal

The inpatient model demonstrated a **clear and meaningful ability to prioritize denial risk**.

#### Key Results

**Top 1% reviewed**
- ~29% of all inpatient denials captured
- ~82% precision (most reviewed claims were truly denied)

**Top 5% reviewed**
- ~32% of denials captured
- ~18% precision

**Top 10% reviewed**
- ~36% of denials captured
- Precision decreases as expected with broader review

#### Interpretation

- Inpatient denials are **highly concentrated** among a small subset of claims.
- Reviewing a very small fraction of claims can prevent a **disproportionately large share of denials**.
- This makes inpatient claims an excellent candidate for **targeted pre-submission review** or **early documentation checks**.

#### Primary Drivers of Inpatient Denial Risk

- Provider historical denial behavior  
- DRG category  
- Length of stay  
- Beneficiary clinical complexity  

These factors align closely with known inpatient reimbursement and medical-necessity requirements.

---

### Outpatient (OP) Claims: Limited Predictability

The outpatient model showed **significantly weaker predictive power**.

#### Key Results

- Recall increased roughly in proportion to review volume
- Precision remained near the base denial rate even at higher review thresholds
- Reviewing 5% of outpatient claims captured only ~5% of denials

#### Interpretation

- Outpatient denials are **more diffuse and less predictable** using available features.
- This suggests outpatient denials are driven more by:
  - coding and modifier errors
  - authorization and eligibility issues
  - administrative factors not captured in SynPUF

This result is **not a modeling failure**, but an important domain insight.

---

### Comparison: Why Separating IP and OP Matters

| Aspect                  | Inpatient | Outpatient |
|------------------------|-----------|------------|
| Predictability         | High      | Low        |
| Risk concentration     | Strong    | Weak       |
| Precision at low review| High      | Near baseline |
| Operational value      | High      | Limited    |

**Key insight:**  
Inpatient and outpatient claims exhibit fundamentally different denial dynamics and should be **modeled and operationalized separately**.

---

### Business Implications

**Inpatient Claims**
- High ROI for early intervention
- Supports focused clinical and coding review
- Can materially reduce denial rates with minimal review volume

**Outpatient Claims**
- Per-claim denial prediction is less effective
- Better suited for trend monitoring, provider-level analytics, or process improvement initiatives rather than claim-level intervention

---

### Final Takeaway

This project demonstrates that denial prediction is **not a one-size-fits-all problem**.

> Inpatient denials are structurally predictable and highly actionable with claims and beneficiary data, while outpatient denials require richer administrative and coding-level signals to achieve similar performance.

Designing models around **how the business actually intervenes**, rather than optimizing abstract metrics, is key to creating real value.

---
## Skills Demonstrated

- Claims data cleaning and schema management
- Feature engineering with domain context
- Leakage-aware modeling
- Precision/recall tradeoff analysis
- Model interpretability
- Translating ML output into business decisions

---

## Author

> Muhammad Afzal