# Telecom Customer Churn Prediction using Machine Learning

## Project Overview

Customer churn is one of the most important business problems in the telecom industry. Acquiring a new customer is often more expensive than retaining an existing one. This project builds a Machine Learning model to predict whether a telecom customer is likely to churn based on customer usage and subscription-related features.

## Objectives

* Analyze telecom customer behavior
* Identify factors contributing to customer churn
* Build and evaluate machine learning models
* Compare multiple classification algorithms
* Visualize feature importance and model performance

## Dataset

The dataset contains telecom customer information including:

* Customer ID
* Service usage metrics
* Subscription details
* Customer behavior features
* Churn status (Target Variable)

Target Variable:

* **0** → Customer Retained
* **1** → Customer Churned

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Machine Learning Workflow

### 1. Data Loading

* Loaded telecom churn dataset using Pandas
* Performed initial inspection of records

### 2. Exploratory Data Analysis (EDA)

* Dataset shape analysis
* Missing value analysis
* Statistical summary generation
* Churn distribution visualization
* Correlation heatmap analysis

### 3. Data Preprocessing

* Removed unnecessary columns
* Feature-target separation
* Train-Test Split
* Feature Scaling using StandardScaler

### 4. Model Development

Implemented multiple machine learning algorithms:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

### 5. Model Evaluation

Evaluated models using:

* Accuracy Score
* Classification Report
* Confusion Matrix
* ROC-AUC Score
* ROC Curve

### 6. Feature Importance Analysis

Random Forest was used to identify the most influential features affecting customer churn.

---

## Project Structure

```text
Telecom-Churn-Prediction/
│
├── 01-customer-churn-prediction-ml.ipynb
├── README.md
├── requirements.txt
└── telecom_churn_dat.csv
```

## Key Visualizations

* Customer Churn Distribution
* Correlation Heatmap
* Confusion Matrix
* ROC Curve
* Feature Importance Chart

---

## Results

The project compares multiple machine learning models and evaluates their ability to predict customer churn.

Performance metrics include:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

The best-performing model can be selected based on business requirements and predictive performance.

---

## Business Impact

This solution can help telecom operators:

* Identify customers at risk of leaving
* Improve customer retention strategies
* Reduce revenue loss due to churn
* Enable targeted marketing campaigns
* Improve customer satisfaction

---

## Future Improvements

* Hyperparameter Tuning using GridSearchCV
* XGBoost Implementation
* LightGBM Implementation
* Class Imbalance Handling (SMOTE)
* Model Deployment using Streamlit
* Real-Time Churn Prediction API

---

## Author

Lavanya L

AI/ML | Telecom Domain | Kubernetes | 5G Core | Generative AI
