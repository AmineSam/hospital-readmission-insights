# Hospital Readmission Insights (Diabetes Care)

Business-oriented analytics and baseline modeling to understand **what drives hospital readmissions** for diabetic patient encounters and to support **proactive follow-up** decisions.

## Project at a glance

- **Use case:** Identify patients and patterns associated with higher readmission risk to reduce avoidable readmissions and improve continuity of care.
- **What this delivers:** Exploratory analysis + statistical validation + baseline ML models (recall-oriented) packaged in a reproducible notebook workflow.

## Problem statement

Hospital readmissions are costly and often preventable. This project analyzes a multi-year set of diabetic patient encounters to:

1. Quantify how readmission rates vary across patient and clinical factors.
2. Validate key relationships with statistical testing.
3. Train baseline classifiers that can flag higher-risk encounters for prioritized follow-up.

## Data

- **Dataset:** 10-year diabetes hospital encounters dataset (commonly referred to as the UCI diabetes readmission dataset; citation/source is referenced in the notebook).
- **Scale:** ~25k+ encounters used in the notebook workflow.
- **Example variables used:**
  - Patient/encounter: age group, time in hospital
  - Clinical context: primary/secondary/tertiary diagnosis (`diag_1`, `diag_2`, `diag_3`)
  - Lab & treatment: A1C/glucose tests, diabetes medication, medication change
  - Utilization/proxy severity: counts of medications, procedures, prior visits (inpatient/outpatient)

## Methodology

### 1) Exploratory analysis (EDA)
- Profile the dataset and distributions, including skew/outliers where relevant.
- Compare **readmission rates** across diagnosis groups and age bands.
- Summarize the most frequent diagnosis categories by age group.

### 2) Statistical validation
- Run a **Chi-square test of independence** to verify whether selected categorical variables
  (e.g., diagnosis group) are significantly associated with readmission outcomes.

### 3) Baseline predictive modeling (recall-oriented)
- Frame the task as **binary classification** (readmitted vs not).
- Use a preprocessing + modeling pipeline:
  - Scaling for numeric features
  - One-hot encoding for categorical features
- Train and compare baseline models:
  - Logistic Regression
  - K-Nearest Neighbors
  - Random Forest
- Tune Logistic Regression via **GridSearchCV**.
- Emphasize **Recall** to minimize missed high-risk patients (false negatives).

## Key findings (high level)

- Readmission risk varies meaningfully by **age bands** and **diagnosis group**.
- Statistical testing indicates a **significant association** between selected clinical categories and readmission.
- Utilization-style signals such as **prior visits** and **overall medication load** appear as strong predictive drivers in the notebook’s analysis.
- The notebook concludes with practical recommendations for which cohorts to prioritize for follow-up.

> For exact metrics, model selection results, and plots, see the notebook outputs.


## How to run

### Option A — Run the notebook (recommended)
1. Create and activate a virtual environment.
2. Install dependencies.
3. Launch Jupyter and run `notebooks/notebook.ipynb`.

Example (Windows / PowerShell):
```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -U pip
pip install pandas numpy scikit-learn matplotlib pingouin jupyter
jupyter notebook
```
