# CreditWise — Loan Approval Prediction

CreditWise is a machine learning project I built to explore how applicant data can be used to predict loan approval decisions.

## The Problem

Banks receive hundreds of loan applications, and reviewing each one manually can be time-consuming and inconsistent. Incorrect decisions can result in financial losses or genuine customers being denied loans.

## The Solution

CreditWise uses historical loan application data to predict whether an application is likely to be approved or rejected.

The model considers factors such as income, credit score, existing loans, debt-to-income ratio, employment status, and the requested loan amount.

The goal is to support faster initial screening, not replace human decision-making.

## Dataset

The [dataset](loan_approval_data.csv) contains **1,000 loan applications with 20 columns**. The target variable, `Loan_Approved`, indicates whether an application was approved or rejected. Of the 1,000 records, 50 have missing target labels.

## What I Did

- Analysed the dataset and handled missing values.
- Explored relationships between applicant details and loan approval through visualizations.
- Applied label encoding, one-hot encoding, and feature scaling.
- Engineered new features using credit score, debt-to-income ratio, and applicant income.
- Trained and compared three machine learning models using accuracy, precision, recall, and F1-score.

One interesting observation from the exploratory analysis was that credit score and debt-to-income ratio had the strongest correlations with loan approval.


## Technologies Used

Python 
NumPy 
pandas 
Matplotlib 
Seaborn 
scikit-learn 
Jupyter Notebook



## How to Run

Install the required libraries:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn notebook
```

Launch Jupyter Notebook:

```bash
python -m notebook
```

Open [Credit_Wise.ipynb](Credit_Wise.ipynb) and run all cells. Make sure the CSV file is in the same folder.

## What's Next?

- Improve the preprocessing pipeline and model validation.
- Explore additional models and hyperparameter tuning.
- Evaluate model explainability and fairness.
- Build an interactive web application for predictions.

This project helped me understand how machine learning can address a practical business problem, from working with raw data to comparing models and interpreting their results. It is an educational prototype, not a validated real-world lending system.

---

**Developed by Arihant Chhajer**
