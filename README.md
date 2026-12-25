# Subscription Churn Prediction

## Project Overview

This project develops a machine learning model to predict which subscribers are likely to cancel their subscriptions within the next 90 days.

The goal is to identify customers at risk of churn early enough for a subscription-based business to prioritize retention campaigns, allocate its retention budget more effectively, and reduce customer attrition.

The project covers the complete machine learning workflow, from exploratory data analysis and feature selection to model development, evaluation, and business recommendations.

## Business Problem

Customer churn directly affects recurring revenue and long-term business growth.

The business needs a way to identify subscribers who are likely to leave within the next 90 days so that retention teams can prioritize customers who may benefit from targeted interventions.

This project addresses the problem by developing a binary classification model that estimates each subscriber's probability of churn.

## Dataset

- **Dataset:** Subscription Churn Prediction 2026 (20k Users)
- **Size:** 20,000 rows and 19 columns
- **Target variable:** `churned_90d`
- **Task:** Binary classification
- **Churn rate:** Approximately 26%
- **Data type:** Synthetic

The dataset contains synthetic subscriber information and does not include real customer data or personal information.

The dataset is distributed under the **CC0 Public Domain** license.

## Project Workflow

1. **Data Loading and Exploration**
   - Data inspection and quality checks
   - Exploratory Data Analysis (EDA)
   - Analysis of churn patterns and feature relationships

2. **Data Preprocessing and Feature Selection**
   - Feature exclusion and leakage considerations
   - Categorical and numerical feature handling
   - Mutual Information analysis

3. **Model Development**
   - Logistic Regression
   - XGBoost
   - CatBoost

4. **Model Evaluation and Selection**
   - Stratified train-validation-test split
   - Hyperparameter tuning and cross-validation
   - ROC-AUC, Precision, Recall, and F1-score
   - Classification threshold optimization

5. **Model Interpretation**
   - Feature importance analysis
   - SHAP analysis
   - SHAP Waterfall Plot for an individual high-risk subscriber

6. **Business Recommendations**
   - Customer risk segmentation
   - Retention campaign prioritization
   - Recommendations for A/B testing

## Model Performance

The following results were obtained on the validation set:

| Model | ROC-AUC | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.7821 | 48.96% | 63.65% | 55.35% |
| XGBoost | 0.7873 | 45.58% | 72.89% | 56.09% |
| CatBoost | **0.7892** | **47.74%** | 68.08% | **56.12%** |

CatBoost was selected as the final model based on its overall validation performance.

XGBoost achieved higher Recall, making it a potential alternative when identifying as many potentially churning subscribers as possible is the primary business objective.

### Final Test Results — CatBoost

The final model was retrained using the combined training and validation sets and evaluated on the previously reserved test set.

- **ROC-AUC:** 0.7858
- **Precision:** 47.37%
- **Recall:** 67.50%
- **F1-score:** 55.67%
- **Classification threshold:** 0.278325

The test results indicate that the model maintains performance on previously unseen data.

## Model Interpretation and Business Insights

SHAP was used to investigate the factors contributing to churn predictions.

The most influential features in the final model included:

- Average weekly viewing hours
- Support tickets during the previous 90 days
- Days since the last login
- Tenure in months
- Recent price increase
- Contract type

The model was also used to segment subscribers into risk categories and generate a customer-level churn risk report.

The resulting report can help a retention team prioritize customers for further analysis and potential intervention.

## Business Recommendations

Potential retention actions include:

- Prioritizing high-risk subscribers for targeted retention campaigns.
- Investigating customer support issues and repeated complaints.
- Reviewing engagement patterns and re-engagement opportunities.
- Evaluating the impact of recent price increases.
- Testing targeted retention strategies through controlled A/B experiments.

The actual business impact of these recommendations must be validated using real customer data and controlled experiments.

## Project Structure

```text
subscription-churn-prediction/
│
├── data/
│   └── subscription_churn.csv
│
├── models/
│   └── catboost_final.cbm
│
├── notebooks/
│   └── Subscription_Churn_Prediction_2026.ipynb
│
├── reports/
│   └── customer_churn_risk_report.xlsx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- CatBoost
- SHAP
- Jupyter Notebook

## Limitations

- **Synthetic Dataset:** The dataset is artificially generated. Its patterns may not represent real subscriber behavior.
- **Temporal Validation:** The dataset does not contain an observation timestamp. Therefore, a time-based split was not possible, and temporal leakage cannot be fully ruled out.
- **Limited Generalizability:** Model performance has not been validated on real-world datasets or other customer populations.
- **Business Impact Not Validated:** Retention recommendations have not been tested in a real business environment. A/B testing is required to measure their actual impact.
- **Classification Threshold:** The selected threshold was optimized on the validation set. The optimal threshold in practice depends on the costs of false positives and false negatives, as well as the available retention budget.

## Future Improvements

- Validate the model using real-world customer data.
- Introduce time-based validation when timestamp information is available.
- Evaluate model performance under different retention campaign budgets.
- Conduct A/B testing to measure the incremental impact of retention interventions.
- Develop a production-ready prediction service with API integration and model monitoring.

## Author

Machine Learning Portfolio Project — 2026