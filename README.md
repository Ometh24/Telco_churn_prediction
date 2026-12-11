# Telco Customer Churn Prediction

CM2604 Machine Learning coursework (Part 01). Predicts whether a telecom customer will churn using KNN, Logistic Regression and Random Forest.

## Dataset
Telco Customer Churn (Kaggle, IBM sample data), 7,043 customers, 21 columns.
File: `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`

## Contents
- `Task1_eda.ipynb`: exploratory data analysis
- `Task2_preprocessing_models.ipynb`: preprocessing, modelling, tuning, evaluation, fairness check
- `results/model_comparison.csv`: default vs tuned test-set results
- `results/fairness_check.csv`: error rates by gender and senior status

## How to run
1. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
2. Open the notebooks in VS Code or Jupyter and Run All (Task 1 first, then Task 2)

## Results (test set, tuned models)
| Model | Recall | F1 | ROC-AUC |
|---|---|---|---|
| KNN | 0.583 | 0.596 | 0.831 |
| Logistic Regression | 0.783 | 0.619 | 0.841 |
| Random Forest | 0.783 | 0.631 | 0.844 |