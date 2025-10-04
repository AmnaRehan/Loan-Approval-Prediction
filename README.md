# 🏦 Loan Approval Prediction

This project predicts whether a loan application will be **approved or rejected** using machine learning.  
The dataset is based on the [Loan Approval Prediction Dataset (Kaggle)](https://www.kaggle.com/) and demonstrates a complete ML workflow — from data cleaning to model evaluation and prediction.

---

## 📂 Project Overview

The goal is to:
1. Handle missing values and encode categorical features.
2. Train a classification model to predict loan approval.
3. Evaluate the model using **precision**, **recall**, and **F1-score** on imbalanced data.
4. Visualize results and make predictions for new applicants.

---

## 🧰 Technologies Used

- **Python 3.x**
- **Pandas** – Data handling
- **NumPy** – Numerical operations
- **Matplotlib / Seaborn** – Visualizations
- **scikit-learn** – Model training and evaluation

---

## 📊 Steps Performed

1. **Data Preprocessing**
   - Removed extra whitespaces from columns.
   - Handled missing numeric values using **median**.
   - Handled missing categorical values using **mode**.
   - Dropped rows with missing target (`loan_status`).

2. **Feature Encoding**
   - Label encoded categorical features (`education`, `self_employed`).
   - Mapped target variable: `Approved → 1`, `Rejected → 0`.

3. **Train-Test Split**
   - Split data using an 80-20 ratio with `stratify=y` to handle imbalance.

4. **Model Training**
   - Trained a **Random Forest Classifier** for prediction.
   - Evaluated using **Precision**, **Recall**, **F1-Score**, and **Accuracy**.

5. **Visualizations**
   - Loan status distribution (bar & pie chart).
   - Model performance comparison (bar chart).

6. **Prediction**
   - Predicted the approval status for a new applicant with confidence probabilities.

---


