# Loan Approval Prediction Using Logistic Regression

## Project Overview

This project uses Logistic Regression, a supervised machine learning classification algorithm, to predict loan approval outcomes based on applicant information such as age, income, credit score and loan amount.

## Dataset

- Dataset: Loan Approval Prediction
- Total records: 500
- Total features: 5
- Input features: Age, Income, CreditScore and LoanAmount
- Target variable: Purchased

## Project Workflow

1. Data Loading
2. Data Exploration and Understanding
3. Data Cleaning and Duplicate Removal
4. Handling Missing Values
5. Feature Selection
6. Train-Test Split
7. Feature Scaling using StandardScaler
8. Logistic Regression Model Training
9. Model Prediction and Evaluation
10. Confusion Matrix Analysis and Visualization
11. Prediction on New, Unseen Data

## Model Performance

| **Metric** | **Score** |
| ---------- | --------- |
| Accuracy   | 81.00%    |
| Precision  | 82.50%    |
| Recall     | 73.33%    |
| F1-Score   | 77.65%    |

### Confusion Matrix

```text
[[48  7]
 [12 33]]
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Conclusion

The Logistic Regression model achieved **81% accuracy** on the test dataset.

The project demonstrates the complete classification workflow, including data exploration, preprocessing, feature scaling, model training, evaluation and prediction on unseen data.

This project helped strengthen my understanding of Logistic Regression and its application to binary classification problems.
