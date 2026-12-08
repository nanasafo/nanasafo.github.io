---
layout: default
title: "Machine Learning: The Prediction"
permalink: /machine-learning/
---

# 2. Machine Learning: The Prediction

**Goal:** predict which adults report cardiovascular disease, and find out whether Medicaid expansion adds anything once personal risk factors are known.

<div class="btn-row">
  <a class="btn primary" href="{{ '/notebooks/ml_notebook.html' | relative_url }}">View the notebook (rendered)</a>
  <a class="btn" href="https://github.com/nanayawosafo/medicaid-cvd-brfss2023/blob/main/notebooks/12_ml_predictive_modeling.ipynb">Open the .ipynb on GitHub</a>
  <a class="btn" href="https://nbviewer.org/github/nanayawosafo/medicaid-cvd-brfss2023/blob/main/notebooks/12_ml_predictive_modeling.ipynb">nbviewer</a>
</div>

**Language:** Python (scikit-learn, XGBoost, imbalanced-learn, pandas, matplotlib)  
**Target:** ever told of a heart attack, coronary heart disease or stroke (binary)

## Workflow: pre-processing to model to evaluation

| Step | What was done |
|---|---|
| Feature engineering | Applied the fixes from the statistics notebook (missing codes, redundant age variable removed); built income, race/ethnicity, region and clinical-risk features |
| Split | Stratified 80/20 train/test split **before** any preprocessing, so no information leaks from the test set |
| Encoding and scaling | One-hot encoding and StandardScaler inside a scikit-learn `Pipeline` / `ColumnTransformer` |
| Class imbalance | Survey weight multiplied by balanced class weight, computed on training labels only |
| Models | Logistic regression, random forest, XGBoost |
| Tuning | 3-fold cross-validated grid search on training data, scored by PR-AUC |
| Threshold | Chosen on a validation split from the training data, then applied once to the test set |
| Evaluation | Confusion matrices, precision, recall, F1, ROC curves and ROC-AUC, precision-recall curves and PR-AUC, Brier score |
| Interpretation | Odds ratios and permutation importance |

## Results on the untouched test set

| Model | ROC-AUC | PR-AUC |
|---|---|---|
| Logistic regression | 0.814 | 0.271 |
| Random forest | 0.813 | 0.273 |
| XGBoost | **0.817** | **0.279** |

* **How to read this:** an ROC-AUC near 0.81 means the models rank a person with CVD above a person without it about 8 times in 10. A PR-AUC near 0.28 is about three times better than chance (the base rate is about 9%).
* **Confusion matrix trade-off:** at the tuned threshold the models catch about **7 in 10** adults with CVD (recall about 0.72). For a screening or outreach tool, missing a sick person (false negative) costs more than an extra check-up (false positive), so recall was favored.
* **Winner:** XGBoost by a small margin; **logistic regression is recommended** because it performs almost as well and is far easier to explain.

<div class="callout">
<strong>Answer to the research question:</strong> predictions are driven by age, diabetes, smoking and income. Medicaid expansion status has an odds ratio of 0.99 and almost no permutation importance. Heart disease follows risk factors and geography, not expansion; expansion's measurable benefit is in <em>access to care</em>. See what this means for people in the <a href="{{ '/social-justice/' | relative_url }}">social justice essay</a>.
</div>
