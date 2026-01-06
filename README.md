# Loan Default Prediction – End-to-End Machine Learning Project

## 📌 Project Overview

This project is an **end-to-end Machine Learning pipeline** for predicting whether a loan applicant is likely to default based on financial and demographic features.

The goal of this project is not only to achieve good performance, but also to demonstrate **correct model selection, clean preprocessing, and sound ML decision-making**, following industry best practices.

---

## 🎯 Problem Statement

Given applicant information such as income, education, credit history, and loan amount,  
we aim to predict:

> **Will the loan be approved (no default) or rejected (high risk of default)?**

This is formulated as a **binary classification problem**.

---

## 📊 Dataset

- Type: Structured / Tabular Data  
- Target Variable: `Loan_Status`
  - `1` → Loan Approved / No Default  
  - `0` → Loan Rejected / Default  

### Features include:
- ApplicantIncome  
- CoapplicantIncome  
- LoanAmount  
- Loan_Amount_Term  
- Credit_History  
- Gender, Married, Education, Property_Area  

---

## 🧠 Machine Learning Pipeline

The project follows a **standard ML workflow**:

1. Problem Definition  
2. Data Loading & Inspection  
3. Exploratory Data Analysis (EDA)  
4. Data Cleaning & Missing Value Handling  
5. Feature Engineering  
6. Train-Test Split  
7. Model Training  
8. Model Evaluation  
9. Model Comparison  
10. Final Model Selection  

---

## 🤖 Models Used

### 1. Logistic Regression (Baseline)
- Simple and interpretable
- Used as a baseline model
- Low variance, higher bias

### 2. Decision Tree
- Captures non-linear patterns
- High variance
- Tends to overfit without constraints

### 3. Random Forest (Final Model)
- Ensemble of Decision Trees (Bagging)
- Reduces overfitting
- Handles feature interactions well
- Best performance among tested models

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

> **Note:** Accuracy alone is not sufficient due to potential class imbalance.

---

## 🏆 Final Results

| Model | Performance Summary |
|------|---------------------|
| Logistic Regression | Strong baseline, underfitting |
| Decision Tree | Overfitting observed |
| Random Forest | Best bias-variance tradeoff |

✅ **Random Forest was selected as the final model** due to its robustness and improved generalization.

---

## 🔍 Key Insights

- Starting with a simple baseline is crucial
- Tree-based models capture non-linear patterns better
- Ensemble methods significantly reduce overfitting
- Proper preprocessing pipelines prevent data leakage

---

## 🛠 Technologies & Libraries

- Python  
- NumPy  
- Pandas  
- Matplotlib / Seaborn  
- Scikit-learn  

---

## 🚀 Future Improvements

- Hyperparameter tuning with GridSearchCV
- Handling class imbalance using SMOTE
- Feature importance analysis
- Model deployment using FastAPI
- Cross-validation for more robust evaluation

---

## 💬 Interview-Ready Explanation

> “I started with Logistic Regression as a baseline model for interpretability.  
Then I tested a Decision Tree, which showed signs of overfitting.  
Finally, I selected Random Forest because it reduced variance while capturing non-linear relationships, resulting in better generalization.”

---

## 👤 Author

**Ehsan Safari**  