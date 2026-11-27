

# Telco Customer Churn Prediction

## Project Overview
This project uses machine learning to predict whether a telecom customer is likely to leave the company (churn).

The goal is to identify potential churners so that businesses can take action to improve customer retention.

## Dataset
- **Source:** [Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Target variable: `Churn`
- `0`: Customer stays
- `1`: Customer leaves

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Work Completed

### 1. Data Cleaning
- Removed the customer ID column.
- Converted `TotalCharges` to numeric.
- Handled missing values.

### 2. Data Preprocessing
- Separated features and target.
- Used OneHotEncoder for categorical features.
- Used StandardScaler for numerical features.
- Used SimpleImputer for missing values.
- Used ColumnTransformer and Pipeline.
- Applied stratified train-test splitting.

### 3. Model Training

Two classification models were trained:

- Logistic Regression
- Random Forest

### 4. Initial Model Results

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.55% | 78.00% |
| Precision | 65.72% | 61.03% |
| Recall | 55.88% | 47.33% |
| F1-score | 60.40% | 53.31% |
| ROC-AUC | 84.18% | 82.16% |

Logistic Regression performed better in this experiment.

### 5. Classification Threshold Tuning

Tested thresholds of 0.2, 0.3, 0.4, 0.5 and 0.6 using validation data.

The 0.4 threshold produced the highest validation F1-score: **64.42%**.

### 6. Tuned Threshold Test Results

Evaluated the model at a 0.4 threshold on the held-out test set.

- Accuracy: 78.14%
- Precision: 57.60%
- Recall: 66.84%
- F1-score: 61.91%
- ROC-AUC: 84.24%

Confusion matrix:

```text
[[851 184]
 [124 250]]
```

## Next Steps
- Logistic Regression hyperparameter tuning with GridSearchCV.
- RandomizedSearchCV experiments.
- Cross-validation.
- Try boosting algorithms such as XGBoost.
- Compare models and select a final model.

## Project Status
In progress.
