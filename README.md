Statistical Models for Healthcare Data

Prognosis and Treatment Effects in Breast Cancer: A Multi-Model Analysis of the Rotterdam Cohort.

I developed a comprehensive statistical analysis in Python using the Rotterdam Breast Cancer dataset (~3,000 patients), structured into four complementary pipelines:

🔹 Classification — Multivariate logistic regression to predict 5-year recurrence and 10-year mortality, validated via repeated cross-validation and checked for model assumptions (multicollinearity, calibration, linearity).

🔹 Survival Analysis — Kaplan-Meier curves and Cox proportional-hazards models to examine recurrence-free and overall survival throughout the entire follow-up period.

🔹 Causal Inference — Estimation of the effect of adjuvant hormonal therapy, comparing four approaches (naive, adjusted regression, IPTW, and propensity-score matching), including covariate balance assessment and sensitivity analysis (E-value).

The most significant finding: a treatment that appeared harmful in a crude comparison proved to be protective once "confounding by indication" was accounted for—a clear example of how, when working with observational data, the choice of methodology determines the final conclusion.

Skills: Python (pandas, statsmodels, lifelines, scikit-learn) · statistical modeling · survival analysis · causal inference · model validation
