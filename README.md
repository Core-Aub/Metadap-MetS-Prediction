# Predicting Metabolic Syndrome (MetS) in Patients with Major Depressive Disorder (MDD)

This repository contains the machine learning code associated with the study on predicting **metabolic syndrome onset at 6 months** in patients initiating antidepressant treatment, using baseline plasma metabolomics profiles.

---

## Background

Antidepressant drugs are associated with significant metabolic side effects, including weight gain and metabolic syndrome. Early identification of at-risk patients could enable timely clinical intervention. This work applies supervised machine learning to baseline (M0) untargeted plasma metabolomics data to predict metabolic syndrome status at 6-month follow-up (mets_M6).

---

## Notebook Overview

The notebook `MetS_Prediction_in_MDD.ipynb` is organized into 6 sections:

| Section | Description |
|---------|-------------|
| 1 | Dependency installation |
| 2 | Library imports |
| 3 | Data loading and preprocessing |
| 4 | Logistic Regression — repeated stratified 10-fold CV baseline |
| 5 | TabNet classifier — training with feature importance extraction |
| 6 | AUC-weighted aggregation of feature importances |

---

## Methods Summary

- **Cross-validation**: Repeated stratified 10-fold CV (10 repeats × 10 folds)
- **Class imbalance**: Handled via `RandomUnderSampler` on training folds
- **Models evaluated**: Logistic Regression, TabNet
- **Metrics**: AUC-ROC, F1-score
- **Feature selection**: TabNet attention-based importances + SelectKBest 
- **Feature importance aggregation**: AUC-weighted scores across all folds

---

## Top Features

**TabNet-identified top 10 metabolites:**
`LGlutamine`, `Hexose`, `lysoPCaC180`, `LPhenylalanine`, `LGlutamic acid`, `PCaaC342`, `LTyrosine`, `LAsparagine`, `LCarnitine`, `PCaeC406`

**SelectKBest-identified top 10 metabolites:**
`LGlutamic acid`, `LLeucine`, `LLysine`, `LProline`, `LTyrosine`, `LValine`, `PCaaC341`, `PCaaC36:4`, `PCaaC384`, `Hexose`

---

## Requirements

```
python >= 3.8
pandas
numpy
matplotlib
torch
scikit-learn
imbalanced-learn
pytorch-tabnet
```

Install all dependencies:
```bash
pip install pytorch-tabnet imbalanced-learn scikit-learn pandas numpy matplotlib torch
```

---

## Data Availability

> ⚠️ **The dataset is not publicly available** due to patient confidentiality constraints.  
> Researchers interested in accessing the data may submit a formal request to the corresponding author.  

---




