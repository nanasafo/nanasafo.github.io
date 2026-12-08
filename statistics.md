---
layout: default
title: "Statistics: The Retrospective"
permalink: /statistics/
---

# 1. Statistics: The Retrospective

**Goal:** describe the data honestly, test whether expansion and non-expansion states really differ, and fix the problems that would mislead a model.

<div class="btn-row">
  <a class="btn primary" href="{{ '/notebooks/statistics_notebook.html' | relative_url }}">View the notebook (rendered)</a>
  <a class="btn" href="https://github.com/nanayawosafo/medicaid-cvd-brfss2023/blob/main/notebooks/11_eda_hypothesis_premodeling.ipynb">Open the .ipynb on GitHub</a>
  <a class="btn" href="https://nbviewer.org/github/nanayawosafo/medicaid-cvd-brfss2023/blob/main/notebooks/11_eda_hypothesis_premodeling.ipynb">nbviewer</a>
</div>

**Language:** Python (pandas, NumPy, statsmodels, SciPy, seaborn, matplotlib)  
**Data:** CDC BRFSS 2023, 425,106 adults, analyzed with survey weights (`_LLCPWT`), strata (`_STSTR`) and clusters (`_PSU`)

## What the notebook covers

| Section | What it does |
|---|---|
| 1. Data integrity | Recodes BRFSS "don't know / refused" codes to missing, compares imputation with deletion, and checks outliers in BMI and other measures |
| 2. Exploratory analysis | Weighted descriptive statistics, distributions of the target (heart attack, coronary heart disease or stroke) and key features, correlation heatmap |
| 3. Hypothesis testing | Design-based (survey-weighted Wald) chi-square tests of expansion status against uninsured, cost barriers, personal doctor and CVD; explains why each test fits and how to read the p-values |
| 4. Pre-modeling diagnosis | Variance Inflation Factor (VIF) for multicollinearity; class imbalance in the CVD outcome and the remedy chosen |
| 5. Summary | The specific fixes carried forward into the machine learning notebook |

## Key results

* **Access to care differs strongly.** Uninsured: 12.4% in non-expansion states vs 6.9% in expansion states; skipped care due to cost: 14.5% vs 10.3% (both p < 0.001, age-adjusted).
* **Heart disease differs only at first glance.** CVD was 9.6% vs 8.4%, but the gap disappeared once Southern region was added (odds ratio 0.99, 95% CI 0.94 to 1.05).
* **Multicollinearity fixed.** Raw age and age group were redundant (VIF 145); after dropping the duplicate, the highest VIF was 2.26.
* **Class imbalance flagged.** Only 11.4% of respondents (8.8% weighted) reported CVD, so accuracy alone would mislead; the ML notebook uses class weighting and PR-AUC.

<div class="callout">
<strong>Why it matters:</strong> the statistics answer the first half of the research question (expansion is linked to better access) and set up the second half (CVD needs a closer look), which the <a href="{{ '/machine-learning/' | relative_url }}">machine learning section</a> tests next.
</div>
