# Customer Churn Prediction

## Project Overview

This project predicts customer churn using the Telco Customer Churn dataset. The goal is to identify which customer behaviors and account features are associated with customers leaving the company.

## Tools Used

- Python
- pandas
- matplotlib
- scikit-learn
- Jupyter Notebook

## Dataset

The dataset contains customer information such as demographics, account details, services used, monthly charges, total charges, and churn status.

## Process

1. Loaded and explored the dataset
2. Cleaned the `TotalCharges` column
3. Handled missing values
4. Performed exploratory data analysis
5. Encoded categorical variables
6. Scaled features
7. Trained a Logistic Regression model
8. Evaluated model performance
9. Interpreted feature importance

## Results

The Logistic Regression model achieved approximately 78.7% accuracy.

Key churn drivers included:

- Total Charges
- Fiber Optic Internet Service
- Streaming Services
- Contract Type
- Customer Tenure

## Key Insight

Customers with longer tenure and long-term contracts were less likely to churn, while customers with higher-cost services were more likely to churn.

## Conclusion

This project demonstrates an end-to-end machine learning workflow including data cleaning, exploratory analysis, preprocessing, model training, evaluation, and interpretation.