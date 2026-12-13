# Customer Churn Prediction

## Project Overview

This project aims to predict customer churn using machine learning techniques based on customer demographics, subscription details, service usage and payment information.

The objective is to identify customers at risk of leaving the company and demonstrate how predictive analytics can support customer retention strategies.

## Dataset

- Original records: 7,043
- Records after data cleaning: 7,032
- Input features: 19
- Target variable: Churn

| Customer Status | Records | Percentage |
|---|---:|---:|
| Retained | 5,163 | 73.42% |
| Churned | 1,869 | 26.58% |

## Methodology

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Analysis
- Data Type Conversion
- Categorical Feature Encoding
- Feature Scaling
- ColumnTransformer
- Automated Machine Learning Pipelines
- Classification Model Comparison
- Model Evaluation and Serialization

## Machine Learning Models

Nine classification algorithms were evaluated:

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Gradient Boosting
- Extra Trees
- AdaBoost
- Naive Bayes
- XGBoost

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7257 | 0.4901 | 0.7968 | 0.6069 | 0.8351 |
| Naive Bayes | 0.6816 | 0.4473 | 0.8396 | 0.5836 | 0.8072 |
| Gradient Boosting | 0.7953 | 0.6387 | 0.5294 | 0.5789 | 0.8386 |
| AdaBoost | 0.7903 | 0.6262 | 0.5241 | 0.5706 | 0.8356 |
| Random Forest | 0.7896 | 0.6345 | 0.4920 | 0.5542 | 0.8135 |

Logistic Regression was selected because it achieved the highest F1-Score among the evaluated models while identifying approximately 80% of customers who churned.

## Confusion Matrix

| Actual / Predicted | Retained | Churned |
|---|---:|---:|
| Retained | 723 | 310 |
| Churned | 76 | 298 |

## Automated Preprocessing Pipeline

The project uses a Scikit-learn Pipeline to combine data preprocessing and model prediction.

- OneHotEncoder for categorical features
- StandardScaler for numerical features
- ColumnTransformer for column-specific transformations
- Logistic Regression for classification

The complete pipeline is saved as a single PKL file, ensuring consistent transformations during training and prediction.

## Key Findings

- Month-to-month customers exhibit higher churn rates.
- Customers with shorter subscription periods are more likely to churn.
- Customers who churn tend to have higher monthly charges.
- Recall and F1-Score provide important insights beyond accuracy when evaluating imbalanced classification problems.

## Potential Business Applications

- Customer churn prediction
- Customer retention strategies
- Customer relationship management (CRM)
- Subscription-based business analytics
- Targeted customer retention campaigns
- Customer risk assessment

## Streamlit Integration

This project is the fourth module of the ongoing Applied AI & Data Science Studio portfolio.

An interactive customer churn prediction application is planned as part of the centralized Streamlit platform.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib

## Environment

- Python 3.13
- Scikit-learn 1.6.1
- XGBoost 3.4.1

## Limitations

The selected model produces a relatively high number of false-positive predictions.

The holdout dataset was used for model comparison and selection. Independent validation is required before production deployment.

Observed relationships between customer characteristics and churn do not necessarily imply causation.

## Dataset Source

[Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Author

Murat Çetin
