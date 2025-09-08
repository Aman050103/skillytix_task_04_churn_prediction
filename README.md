# Task 04 - Predicting Customer Churn

## Objective
Predict whether a customer will churn (leave the telecom service) using machine learning techniques.

## Dataset
- Source: [Kaggle - Telco Customer Churn Dataset](https://www.kaggle.com/blastchar/telco-customer-churn)
- File used: `WA_Fn-UseC_-Telco-Customer-Churn.csv`

## Steps Performed
1. Data cleaning and handling missing values.
2. Encoding categorical variables:
   - Label Encoding for binary columns.
   - One Hot Encoding for multi-class categorical variables.
3. Scaling numerical features using StandardScaler.
4. Splitting data into training and testing sets.
5. Training two models:
   - Logistic Regression
   - Random Forest Classifier
6. Evaluating models using accuracy and classification reports.
7. Visualizing top features using Random Forest feature importance.
8. Saving the final model using joblib for deployment.

## Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- joblib

## Output
- `churn_prediction.ipynb` - Jupyter Notebook with complete workflow
- `customer_churn_model.pkl` - Saved ML model
