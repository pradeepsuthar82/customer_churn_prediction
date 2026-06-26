# Customer Churn Prediction using Machine Learning

## Project Overview

Customer churn is one of the biggest challenges faced by businesses. Predicting customer churn helps companies identify customers who are likely to leave and take preventive actions to improve customer retention.

This project builds a machine learning classification model to predict whether a customer will churn based on account information and service usage.

---

## Problem Statement

Customer retention is more cost-effective than acquiring new customers. The goal of this project is to analyze customer behavior and build a predictive model that classifies whether a customer will churn.

---

## Dataset

The dataset contains **3,333 customer records** with **11 features** related to customer account information, service usage, and billing.

### Target Variable

- **Churn**
  - 0 → Customer will not churn
  - 1 → Customer will churn

### Features

- AccountWeeks
- ContractRenewal
- DataPlan
- DataUsage
- CustServCalls
- DayMins
- DayCalls
- MonthlyCharge
- OverageFee
- RoamMins

---

## Project Workflow

1. Data Collection
2. Data Exploration
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Model Comparison
10. Model Saving

---

## Exploratory Data Analysis

The following analyses were performed:

- Dataset Overview
- Missing Value Analysis
- Duplicate Record Check
- Statistical Summary
- Customer Churn Distribution
- Feature Distribution
- Correlation Heatmap
- Boxplots
- Pairplot
- Feature Importance Visualization

---

## Machine Learning Models

The following classification algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

---

## Evaluation Metrics

Model performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook
- Pickle

---

## Project Structure

```
customer-churn-prediction/
│
├── data/
│   ├── raw/
│   │   └── telecom_churn.csv
│   └── processed/
│
├── notebooks/
│   └── customer_churn_analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── train_model.py
│   └── predict.py
│
├── models/
│   └── churn_model.pkl
│
├── images/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/customer-churn-prediction.git
```

Move to the project directory:

```bash
cd customer-churn-prediction
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

Open Jupyter Notebook:

```bash
jupyter notebook
```

Or run the training script:

```bash
python src/train_model.py
```

---

## Results

The project successfully predicts customer churn using multiple machine learning algorithms.

The trained models were compared using several classification metrics, and the best-performing model was selected for deployment.

---

## Key Findings

- Customers making more customer service calls are more likely to churn.
- Customers with contract renewals are less likely to churn.
- Monthly charges and overage fees significantly influence churn behavior.
- Data usage patterns also contribute to customer retention.

---

## Future Improvements

- Hyperparameter Tuning
- XGBoost Classifier
- LightGBM Classifier
- Feature Engineering
- Cross Validation
- Streamlit Web Application
- Real-Time Customer Churn Prediction Dashboard

---

## Author

**Pradeep Suthar**

---

## License

This project is licensed under the MIT License.

---

## Acknowledgements

- Kaggle
- Scikit-Learn Documentation
- Pandas Documentation
- Matplotlib Documentation
