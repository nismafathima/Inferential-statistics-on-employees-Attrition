# Inferential Statistics on Employee Attrition

Rigorous hypothesis-testing study on the IBM HR Analytics Employee Attrition dataset (1,470 employees),
going beyond p-values to check test assumptions, report effect sizes, and diagnose model validity.

## Key Techniques
- **Two-sample t-test** (Welch/Student, auto-selected via Levene's test) — income by attrition status, with Cohen's d and 95% CI
- **One-way ANOVA + Tukey HSD post-hoc** — income across departments, with eta-squared
- **Chi-square test of independence** — overtime vs. attrition, with Cramer's V
- **Multiple logistic regression** with full diagnostics:
  - Multicollinearity check (VIF)
  - Linearity-of-the-logit check (Box-Tidwell)
  - Influence diagnostics (Cook's distance)
  - Odds ratios with 95% confidence intervals
  - McFadden's pseudo R²

## Results Snapshot
- Employees who left earn significantly less than those who stayed (t=-7.48, p<0.001, mean difference ≈ $2,046, 95% CI [$1,510, $2,581]).
- Monthly income differs significantly across departments (F=3.20, p=0.041), though the effect size is small (η²=0.004).
- Overtime is strongly associated with attrition (χ²=87.56, p<0.001, Cramer's V=0.244 — medium association).
- After adjusting for all other factors, OverTime (OR=4.88), NumCompaniesWorked, DistanceFromHome, JobSatisfaction, EnvironmentSatisfaction, WorkLifeBalance, and Age remain significant independent predictors of attrition (McFadden's pseudo R² = 0.171).

## Stack
Python · pandas · NumPy · SciPy · statsmodels · seaborn · matplotlib

## Dataset
IBM HR Analytics Employee Attrition & Performance — 1,470 employees, 35 attributes, binary attrition outcome.
Originally released by IBM on Kaggle: https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

## Files
- `Inferential_Statistics_Employee_Attrition.ipynb` — full analysis, pre-executed with all outputs
- `employee_attrition.csv` — dataset
- `fig1-5*.png` — exported figures
