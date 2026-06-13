# Telco Customer Churn Prediction

## Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. Retaining existing customers is often more cost-effective than acquiring new ones. This project aims to predict whether a customer is likely to churn based on demographic information, service usage, subscription details, and customer behavior.

The project uses multiple machine learning algorithms and compares their performance to identify the most effective model for churn prediction.

---

## Problem Statement

Develop a machine learning model to identify customers who are likely to leave the telecom service, enabling proactive retention strategies and reducing customer loss.

---

Dataset source: Kaggle (or wherever you got it from)
## Dataset Features

* Age
* Gender
* Tenure
* Usage Frequency
* Support Calls
* Payment Delay
* Subscription Type
* Contract Length
* Total Spend
* Last Interaction
* Churn (Target Variable)

---

## Data Preprocessing

* Removed missing values
* Dropped CustomerID column
* Encoded categorical variables using One-Hot Encoding
* Applied feature scaling for Logistic Regression, KNN, and SVM
* Performed train-test split with stratification

---

## Exploratory Data Analysis

The following analyses were performed:

* Churn distribution analysis
* Correlation heatmap
* Outlier analysis
* Feature importance analysis

### Key Insights

* Customers with more support calls were more likely to churn.
* Payment delays showed a positive relationship with churn.
* Customers with higher total spending were less likely to leave the service.
* Contract type played an important role in customer retention.

---

## Machine Learning Models Used

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)
6. XGBoost

---

## Model Performance

| Model               | Accuracy | Precision | Recall  | F1 Score |
| ------------------- | -------- | --------- | ------- | -------- |
| Logistic Regression | 0.9808   | 0.9848    | 0.9813  | 0.9830   |
| Decision Tree       | 0.9998   | 0.9998    | 0.99988 | 0.99984  |
| Random Forest       | 0.9945   | 0.9905    | 0.99988 | 0.99519  |
| KNN                 | 0.9875   | 0.9947    | 0.98328 | 0.98895  |
| SVM                 | 0.9936   | 0.9931    | 0.99564 | 0.99437  |
| XGBoost             | 0.9977   | 0.9966    | 0.99924 | 0.99793  |

---

## Best Performing Model

Decision Tree achieved the highest F1 Score on this dataset.

However, XGBoost and Random Forest also demonstrated excellent performance and are generally preferred for real-world deployment due to their robustness and generalization capability.

---

## Feature Importance

Random Forest feature importance analysis identified the following key factors influencing customer churn:

* Support Calls
* Total Spend
* Payment Delay
* Contract Length
* Age

These features can help telecom companies identify high-risk customers and improve customer retention strategies.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* Jupyter Notebook

---

## Project Workflow

Data Cleaning → EDA → Feature Engineering → Model Training → Model Evaluation → Feature Importance Analysis → Business Insights

---

## Future Improvements

* Hyperparameter tuning using GridSearchCV
* Cross-validation
* Model deployment using Streamlit or Flask
* Real-time churn prediction dashboard

---

## Author

Garima

B.Tech Computer Science Engineering
