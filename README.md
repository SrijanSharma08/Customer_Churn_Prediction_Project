# Customer Churn Prediction Project

This project predicts whether a customer is likely to churn based on their historical behavior and attributes.  
It uses a machine learning model trained on a structured customer dataset.

---

## Problem Statement

Customer churn is a critical issue for subscription-based and service-oriented businesses.  
The goal of this project is to:

- Analyze customer data
- Train a classification model to predict churn (Yes/No)
- Evaluate model performance using common ML metrics

---

## Dataset

- File: `customer_churn.csv`
- Each row represents a customer.
- Example features (edit according to your actual columns):
  - `gender`
  - `SeniorCitizen`
  - `tenure`
  - `MonthlyCharges`
  - `TotalCharges`
  - `Contract`
  - `PaymentMethod`
  - `Churn` (target variable)

You can open and explore the data inside `Main.ipynb`.

---

## Model & Approach

All steps are implemented in **`Main.ipynb`**:

1. **Data Loading & Cleaning**
   - Load `customer_churn.csv`
   - Handle missing values
   - Encode categorical variables
   - Scale / normalize numerical features (if applied)

2. **Train–Test Split**
   - Split dataset into training and testing sets

3. **Model Training**
   - Algorithm used: e.g. **Logistic Regression / Random Forest / XGBoost** (edit accordingly)
   - Fit the model on training data

4. **Evaluation**
   - Accuracy
   - Confusion matrix
   - Classification report (precision, recall, F1-score)
   - Optional: ROC–AUC, feature importance

---

## Tech Stack

- Language: **Python 3**
- Notebook: **Jupyter / VS Code**
- Libraries (specified in `requirements.txt`), e.g.:
  - `pandas`
  - `numpy`
  - `scikit-learn`
  - `matplotlib`
  - `seaborn`

---

## ⚙️ Setup & Installation

### 1️⃣ Clone the repository

```bash
