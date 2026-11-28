# Leakage-Aware Irrigation Need Classification

## Project Overview
This research compares six machine learning classifiers for irrigation-need classification using soil, weather and crop data, investigating feature dependence, potential target leakage and model reliability.

## Machine Learning Models
- Decision Tree
- Random Forest
- Extra Trees
- Gradient Boosting
- Logistic Regression
- Support Vector Machine

## Methodology
- Exploratory data analysis
- Hyperparameter optimisation using GridSearchCV
- Permutation feature importance
- Feature-ablation experiments
- Group-wise validation
- Repeated stratified cross-validation
- Ordinal-aware evaluation

## Key Results

| Metric | Gradient Boosting |
|---|---:|
| Accuracy | 99.85% |
| Macro-F1 | 0.9917 |
| Balanced accuracy | 0.9851 |
| Repeated CV macro-F1 | 0.9852 |
| Ordinal MAE | 0.0015 |
| Quadratic weighted kappa | 0.9976 |

## Dataset
Source: Kaggle – Irrigation Water Requirement Prediction Dataset.

https://www.kaggle.com/datasets/miadul/irrigation-water-requirement-prediction-dataset

## Research Limitations
The dataset is potentially synthetic, with undocumented target-generation procedures. High classification accuracy does not establish real-world agricultural reliability or measurable water conservation.

## Installation
Install the required Python libraries using:

`pip install -r requirements.txt`

Download the dataset, place it in the repository directory and execute the Jupyter Notebook.
