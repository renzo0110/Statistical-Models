# Rotterdam Breast Cancer Study – Prediction and Causal Inference

**Clinical question:** Can we predict 5-year recurrence and 10-year mortality, and what is the effect of adjuvant hormonal therapy once confounding is controlled?

**Data:** Rotterdam cohort, n ≈ 2,982 patients (public dataset).

**Methods**
- Logistic regression for 5-year recurrence and 10-year mortality
- Cox proportional hazards models for time-to-event outcomes
- Causal inference: propensity score, IPTW, matching

**Key result:** [e.g. the crude analysis suggests hormonal therapy is harmful (HR [x]); after IPTW the effect reverses (HR [y])]

**Files:** `code_rengifo_final.ipynb` (full pipeline) · `Report_SMHD_Rotterdam_Rengifo.pdf` (6-page report)

**Tools:** Python (lifelines, scikit-learn, statsmodels)




Statistical Models for Healthcare Data

Prognosis and Treatment Effects in Breast Cancer: A Multi-Model Analysis of the Rotterdam Cohort.

I developed a comprehensive statistical analysis in Python using the Rotterdam Breast Cancer dataset (~3,000 patients), structured into four complementary pipelines:

🔹 Classification — Multivariate logistic regression to predict 5-year recurrence and 10-year mortality, validated via repeated cross-validation and checked for model assumptions (multicollinearity, calibration, linearity).

🔹 Survival Analysis — Kaplan-Meier curves and Cox proportional-hazards models to examine recurrence-free and overall survival throughout the entire follow-up period.

🔹 Causal Inference — Estimation of the effect of adjuvant hormonal therapy, comparing four approaches (naive, adjusted regression, IPTW, and propensity-score matching), including covariate balance assessment and sensitivity analysis (E-value).

The most significant finding: a treatment that appeared harmful in a crude comparison proved to be protective once "confounding by indication" was accounted for—a clear example of how, when working with observational data, the choice of methodology determines the final conclusion.

Skills: Python (pandas, statsmodels, lifelines, scikit-learn) · statistical modeling · survival analysis · causal inference · model validation
