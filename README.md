# Employee Attrition Predictor

Predicting which employees are likely to leave - using HR data, SQL, and a Random Forest model.

## What it does

Takes HR data (overtime, job satisfaction, tenure, salary) and predicts employee attrition. Used SQL to extract and query the data, then built a Random Forest classifier in Python that achieved -86% accuracy.

## Tech
 Python - Pandas, Matplotlib
 SQL - SQLite
 Dataset - (IBM HR Analytics on Kaggle)(https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

## Key Findings
 Overtime was the strongest predictor of attrition
 Employees with low job satisfaction (score 1–2) were most at risk
 Sales had the highest attrition rate by department


## How to run
1. Download the dataset from Kaggle
2. Open `attrition_model.ipynb` in Google Colab
3. Upload the CSV and run all cells
