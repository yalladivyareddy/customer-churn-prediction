# Customer Churn Prediction

This project predicts whether a telecom customer will churn using machine learning models.

## Dataset
The dataset used is the Telco Customer Churn Dataset which contains customer information such as gender, tenure, internet service, contract type, and payment method.

Target variable:
Churn
- 1 → Customer leaves the service
- 0 → Customer stays

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Encoding
5. Handling Class Imbalance using SMOTE
6. Model Training
7. Cross Validation
8. Model Evaluation
9. Saving Model and Encoders
10. Prediction on New Data

## Models Used

- Logistic Regression
- Decision Tree
- Random Forest

Random Forest achieved the best performance.

## Technologies Used

Python  
Pandas  
NumPy  
Scikit-learn  
Matplotlib  
Seaborn  
Imbalanced-learn

## Project Structure

customer-churn-prediction

data  
telco_churn.csv  

notebooks  
churn_prediction.ipynb  

models  
churn_model.pkl  
encoders.pkl  

## Author

Yalla Divya Reddy