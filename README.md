# Photocatalytic_CO2_ML
Machine learning models for predicting product yield in photocatalytic CO₂ conversion reactions.
# Machine Learning Models for Photocatalytic CO₂ Conversion

This repository contains the code of the study:

> **"Machine learning-assisted prediction and mechanistic interpretation of product yield in photocatalytic CO₂ conversion"**

## 📄 Overview
We developed and compared multiple machine learning algorithms (DT, RF, kNN, MLPR, SVR, GBR) to predict product yield in photocatalytic CO₂ conversion reactions. The Gradient Boosting Regressor achieved the highest accuracy (R² = 0.98, MAE = 0.024) while maintaining short training time (<1s). SHAP feature importance and interaction analyses were performed to link statistical outputs to photocatalytic mechanisms.

## 📂 Repository Structure
- `data/` – Literature-mined and preprocessed dataset.
- `notebooks/` – Jupyter notebooks for model training and evaluation.
- `scripts/` – Python scripts for data preprocessing, model training, and SHAP analysis.
- `figures/` – Figures from the manuscript.
- `requirements.txt` – Python dependencies.
