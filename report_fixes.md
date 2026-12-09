# Report fixes (ready to paste)

Numbers are rounded on purpose (AUC about 0.6, no PFI or LOFO ranks): they then hold for any run of the notebook, and the exact values are in the cited tables.

## (a) Section 1: baseline and model choice
Replace "For the prediction we have trained 3 different models: linear regression, ..." with:

> We trained 3 models: a logistic regression, a Random Forest and an XGBoost tuned by cross-validation. Baselines are the majority class (AUC 0.5, accuracy 0.913) and the logistic regression. All models reach an AUC of about 0.6 (Table 1). We explain the XGBoost because it has the best cross-validated AUC (better than both other models in 5 of 5 folds, Table 1a), not because it is less interpretable.

## (b) Q2: corrected sentence
Replace "As demonstrated by SHAP values plot, Permutation Feature Importance (PFI) plot and Leave one Feature Out (LOFO) plot, this feature carries minimal impact on the predictions (Fig. 3c)." with:

> In the diabetic model SHAP gives A1Cresult some weight, but shuffling it (PFI) or removing it (LOFO) does not change the AUC (Fig. 3c, Table Q2c): its information is probably redundant with other features.

## (c) Q3: Check and Caveat
Add at the end of Q3:

> Check: other error targets (3, 7, 9%) and 10 other random calibration / evaluation splits give the same picture (5% target reached every time, coverage about a third of the patients, Table Q3c). Caveat: the coverage depends on the random split, the subgroups are small, so only large gaps between them are reliable, and the low-risk group mostly reflects less severe patients.

## (d) Limitations: dropped features
Add:

> number_inpatient and discharge_disposition_id were dropped on purpose; adding them back raises the test AUC from about 0.60 to about 0.66 (Table L1), so our explanations describe a model without its strongest proxies of severity.

## (e) Extra label
Title: "Extra (B): If HbA1c were lowered, would a diabetic patient avoid early readmission?"
Add after the title:

> This extra is a B: our own question, answered with counterfactual explanations, a method from the course.

## (f) Code link
https://github.com/Pokemax28/Projet/blob/main/dataset2_diabetes_readmission_final_v2.ipynb

## (g) Typos
- Hb1Ac -> HbA1c (all occurrences)
- "It can be red feature" -> "It can be read as a feature"
- "redacted the report" / "redacted the poster" -> "wrote the report" / "wrote the poster"
- "choosen" -> "chosen"
- "interpret ability" -> "interpretability"
- "an hospital stay" -> "a hospital stay"
- "linear regression" -> "logistic regression" (covered by (a))
