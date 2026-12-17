# Customer-Classification-using-Logistic-Regression

## 1. Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer will continue using a telecommunication service or leave the company.

Customer churn is an important problem for telecom companies because losing customers can affect business growth and revenue.

In this project, Logistic Regression is used to classify customers into two categories: Churn (Yes) and No Churn (No). The model learns from customer information such as tenure, monthly charges, total charges, contract type and internet service.

## 2. Project Objectives

- To analyze customer information using Python.
- To understand customer churn behavior.
- To preprocess and prepare the dataset for Machine Learning.
- To build a Logistic Regression classification model.
- To predict whether customers will leave or continue the service.
- To evaluate model performance using different evaluation metrics.

## 3. Dataset Description

The Telco Customer Churn dataset is used for this project.

**Dataset Details:**
- Dataset Name: WA_Fn-UseC_-Telco-Customer-Churn.csv
- Total Records: 7,043
- Total Features: 21
- Target Column: Churn
- Problem Type: Binary Classification

The dataset contains customer details, services used, account information, payment methods and churn status.

### Important Features

| Feature | Description |
|---|---|
| Gender | Customer gender |
| SeniorCitizen | Senior citizen status |
| Partner | Whether customer has a partner |
| Dependents | Whether customer has dependents |
| Tenure | Number of months as a customer |
| PhoneService | Phone service availability |
| InternetService | Type of internet service |
| Contract | Type of customer contract |
| MonthlyCharges | Monthly service charges |
| TotalCharges | Total amount charged |
| Churn | Customer churn status |

## 4. Technologies Used

- **Python:** Programming language used for implementation.
- **Pandas:** Used for loading and handling dataset.
- **NumPy:** Used for numerical operations.
- **Scikit-learn:** Used for Machine Learning model development.
- **Matplotlib:** Used for data visualization if required.
- **Jupyter Notebook:** Used to write and execute Python code.

## 5. Machine Learning Algorithm

### Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

It predicts the probability of a customer leaving the telecom service.

In this project:
- 0 represents No Churn.
- 1 represents Churn.

The model uses customer details to predict the churn status.

## 6. Project Implementation

The project is implemented using the following steps:

**Step 1: Import Libraries**

Required Python libraries are imported for data processing, model training and evaluation.

**Step 2: Load Dataset**

The Telco Customer Churn CSV dataset is loaded using Pandas.

**Step 3: Data Exploration**

The first five records, dataset information, number of rows and columns are examined.

**Step 4: Missing Value Checking**

Missing values are identified and handled before training the model.

**Step 5: Data Preprocessing**

Categorical values are converted into numerical values using Label Encoding. TotalCharges is converted into numeric format.

**Step 6: Feature Selection**

Independent variables (X) and the dependent variable (Y) are selected.

**Step 7: Train-Test Splitting**

The dataset is divided into training and testing data to evaluate model performance.

**Step 8: Feature Scaling**

StandardScaler is used to scale numerical features.

**Step 9: Model Training**

Logistic Regression is trained using the training dataset.

**Step 10: Prediction**

The trained model predicts customer churn using the testing dataset.

**Step 11: Model Evaluation**

The model performance is evaluated using accuracy score, confusion matrix and classification report.

## 7. Model Evaluation Metrics

The following evaluation metrics are used:

- **Accuracy Score:** Measures the percentage of correctly predicted results.
- **Confusion Matrix:** Shows correct and incorrect predictions for both classes.
- **Precision:** Measures how many predicted positive results are actually positive.
- **Recall:** Measures how many actual positive cases are correctly identified.
- **F1-Score:** Represents the balance between precision and recall.

## 8. Results

The Logistic Regression model is trained and tested using the Telco Customer Churn dataset.

The model produces predictions for customer churn and evaluates its performance using classification metrics.

**Model Details:**
- Algorithm: Logistic Regression
- Dataset Size: 7,043 records
- Training Data: 80%
- Testing Data: 20%
- Evaluation: Accuracy, Confusion Matrix and Classification Report

## 9. Applications

- Identifying customers who may leave a telecom company.
- Understanding customer behavior.
- Supporting customer retention strategies.
- Improving customer satisfaction.
- Helping telecom companies make better business decisions.

## 10. Conclusion

This project demonstrates the application of Machine Learning in predicting customer churn using Logistic Regression.

The model analyzes customer information and predicts whether a customer is likely to leave the telecom service. This project provides practical knowledge of data preprocessing, feature selection, model training, prediction and model evaluation.

## 11. Future Enhancement

- Improve prediction accuracy using other classification algorithms.
- Identify the major factors responsible for customer churn.
- Develop a user-friendly web application for churn prediction.
- Compare the performance of different Machine Learning algorithms.
