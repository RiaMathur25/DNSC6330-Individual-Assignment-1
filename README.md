# COMPAS Analysis — Python
## Individual Homework 1

## A) Purpose of the Analysis

This repository contains a complete Python translation of the R-based COMPAS recidivism analysis. The original R workflow examined whether the COMPAS risk-assessment tool — used in US criminal justice sentencing decisions — produced racially disparate error rates. The Python notebook replicates every substantive step of the R analysis:

1. **Data loading** from ProPublica's public GitHub repository
2. **Exploratory data analysis (EDA)**: demographic breakdowns, score distributions, cross-tabulations, and correlation analysis
3. **Data cleaning and preprocessing**: filtering rules, type conversions, and factor coding with reference levels matching the R workflow
4. **Logistic regression model**: predicting COMPAS score category (High vs Low) from demographics, criminal history, and recidivism outcome
5. **Model diagnostics**: overall confusion matrix with accuracy, precision, recall, FPR, and FNR
6. **Fairness analysis**: group-conditional confusion matrices and FPR/FNR disparity table by race (ProPublica framing), with visualisations

The finding is that **FPR(Black) > FPR(White)** and **FNR(White) > FNR(Black)**, illustrating the alignment gap: minimising training loss does not guarantee equitable outcomes across protected groups.

## B) Python Libraries Used

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, filtering, groupby, cross-tabs |
| `numpy` | Numerical operations, indicator encoding |
| `matplotlib` | Bar charts and disparity visualisations |
| `statsmodels` | Logistic regression (`smf.logit`) with formula API |
| `scikit-learn` | `confusion_matrix` utility |


## C) Instructions for Reproducing the Results (Google Colab)

1. Open [Google Colab]
2. Upload `Individual_Assignment_1.ipynb` via **File → Upload notebook**
3. Run all cells: **Runtime → Run all**


