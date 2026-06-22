# EasyVisa: Visa Approval Prediction using Machine Learning

This project builds a machine learning classification model to predict whether a visa application is likely to be certified or denied. The goal is to support data-driven shortlisting of applications based on applicant, employer, wage, and employment-related attributes.

## Problem Statement

The Office of Foreign Labor Certification processes a large number of employer applications for foreign labor certification. As application volume increases, manual review becomes time-consuming. This project uses machine learning to identify applicant profiles with higher chances of visa certification.

## Objective

- Predict whether a visa case will be certified or denied.
- Identify the key factors influencing visa approval decisions.
- Recommend applicant profiles that are more likely to be certified.

## Dataset

The dataset contains information about visa applications, employees, employers, wage details, and employment conditions.

## Features

- case_id
- continent
- education_of_employee
- has_job_experience
- requires_job_training
- no_of_employees
- yr_of_estab
- region_of_employment
- prevailing_wage
- unit_of_wage
- full_time_position

## Target Variable

- case_status: Indicates whether the visa application was certified or denied.

## Methodology

1. Data understanding
2. Exploratory data analysis
3. Data preprocessing
4. Feature encoding
5. Model building
6. Model evaluation
7. Business interpretation

## Models Used

- Logistic Regression
- Decision Tree
- Random Forest
- Bagging and Boosting models
- XGBoost / Gradient Boosting models

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Files

| File | Description |
|---|---|
| EasyVisa.csv | Dataset used for model development |
| easyvisa_visa_approval_prediction.ipynb | Main notebook containing analysis and model development |
| easyvisa_visa_approval_prediction.html | HTML version of the final notebook/report |
| requirements.txt | Python dependencies |

## How to Run

Install the required dependencies:

pip install -r requirements.txt

Open the notebook:

jupyter notebook easyvisa_visa_approval_prediction.ipynb

## Author

Indulekha K. P.  
GitHub: https://github.com/IndulekhaKP
