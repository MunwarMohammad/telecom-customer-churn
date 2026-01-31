# Telecom Customer Churn Prediction

This project predicts **telecom customer churn** using supervised machine learning models.  
It includes preprocessing, baseline model comparison, hyperparameter tuning, and evaluation using standard classification metrics.

---

## Folder Structure

telecom-customer-churn/
├── data/ # dataset (xls/csv)
├── notebooks/ # Jupyter notebooks
├── reports/ # images, results, exports
├── src/ # (optional) python scripts
├── requirements.txt
├── README.md
└── .gitignore


---

## Notebooks

1. **`notebooks/telecom_customer_churn.ipynb`**  
   Data cleaning + preprocessing

2. **`notebooks/telecom_customer_churn part2 (1).ipynb`**  
   Model training + evaluation + hyperparameter tuning  
   Models include Logistic Regression, KNN, SVM, Decision Tree, Random Forest, Gradient Boosting, XGBoost.

---

## Dataset

- **Target column:** `Customer Status`
- Data file located in: `data/Preprocessed_data.xls` (or CSV)

---

## How to Run

### 1) Setup environment

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate


### 2) Install dependencies: 
        pip install -r requirements.txt

###3) Start Jupyter
        jupyter notebook
    - Run notebooks from the notebooks/ folder.

**Evaluation Metrics**

- Accuracy
- Precision / Recall / F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve
- Precision–Recall Curve


**Future Improvements**

- Handle class imbalance (SMOTE / class weights)
- Explainability (SHAP)
- Save best model for deployment
- Streamlit app for predictions

Author:
**Munwar Mohammad**
**MS in Data Science**

