# Customer Churn Prediction

##  Overview

This project aims to predict customer churn using machine learning.
It is based on a Kaggle competition dataset, where the goal is to identify customers who are likely to leave a service.

---

##  Dataset

* `train.csv` – Training data with target variable (`Churn`)
* `test.csv` – Test data for predictions
* `sample_submission.csv` – Submission format

**Target Variable:**

* `Churn` → 0 (No), 1 (Yes)

---

##  Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* XGBoost

---

##  Data Preprocessing

* Removed unnecessary columns (`id`)
* Converted target (`Yes/No → 0/1`)
* Handled missing values
* Converted `TotalCharges` to numeric
* Applied One-Hot Encoding for categorical features

---

##  Model

* XGBoost Classifier used for training
* Split data into training and validation sets
* Evaluated using ROC-AUC score

---

## Result

* Achieved a good baseline performance on validation data
* Model can effectively identify potential churn customers

---

##  Output

* Generated `submission.csv` file for Kaggle submission

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

---

##  Author

* Tanvi Patil
