# Lung_Cancer_Prediction
Predicts lung cancer using logistic regression. The dataset is cleaned, encoded, visualized, and balanced using ADASYN. Feature engineering and correlation analysis enhance model accuracy. Final model shows strong classification performance.


# Lung Cancer Prediction using Logistic Regression

## Project Overview

This project focuses on the preprocessing, visualization, feature engineering, and classification of a publicly available lung cancer survey dataset. The objective is to predict lung cancer diagnoses using machine learning, with a primary focus on Logistic Regression.

---

## Dataset

- **Source**: `survey_lung_cancer.csv`
- **Attributes**: Includes categorical (e.g., `SMOKING`, `ANXIETY`) and numerical (e.g., `AGE`) features
- **Target Variable**: `LUNG_CANCER`

---

## Workflow Summary

### 1. Data Loading and Preprocessing
- Loaded the dataset from Google Drive using pandas.
- Removed duplicate entries.
- Verified no missing values.
- Converted categorical variables to numeric using `LabelEncoder`:
  - `GENDER`: Male = 1, Female = 0
  - Other binary fields (YES/NO): YES = 1, NO = 0

### 2. Exploratory Data Analysis
- The `LUNG_CANCER` class was imbalanced.
- Count plots and group-wise bar charts were used to visualize the relationship between features and the target.
- Based on weak correlation, the following features were dropped:
  - `GENDER`, `AGE`, `SMOKING`, `SHORTNESS OF BREATH`

### 3. Feature Engineering
- Correlation analysis was performed.
- A new feature `ANXYELFIN` was created by multiplying `ANXIETY` and `YELLOW_FINGERS` due to their high correlation.

### 4. Handling Class Imbalance
- Applied ADASYN (Adaptive Synthetic Sampling) to oversample the minority class and balance the dataset.

### 5. Model Training
- Model: Logistic Regression (`sklearn.linear_model`)
- Train-test split: 75% training, 25% testing
- Evaluation metrics: Accuracy, F1-score, and full Classification Report

---

## Model Performance

The Logistic Regression model achieved the following results on the test set:

| Metric         | Class 0 | Class 1 | Accuracy | Macro Avg | Weighted Avg |
|----------------|---------|---------|----------|-----------|---------------|
| Precision      | 0.96    | 1.00    | 0.97     | 0.98      | 0.98          |
| Recall         | 1.00    | 0.95    |          | 0.97      | 0.97          |
| F1-Score       | 0.98    | 0.97    |          | 0.97      | 0.97          |
| Support        | 64      | 56      | 120      | 120       | 120           |

- **Overall Accuracy**: 97%
- **Class 0 (No Lung Cancer)**: Perfect recall (1.00) with high precision (0.96)
- **Class 1 (Lung Cancer)**: Perfect precision (1.00) with high recall (0.95)

The model demonstrates strong predictive performance across both classes, with a good balance between precision and recall.
