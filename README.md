# Classification Lab — Bank Marketing Dataset

**Author:** Catalina Ospina Borda  
**Date:** 24 May 2026  
**Framework:** PySpark (Spark ML)

---

## Description

Binary classification project to predict whether a bank client will subscribe to a term deposit, based on data from a direct marketing campaign. The dataset is the **Bank Marketing dataset** from the UCI Machine Learning Repository, processed using **Apache Spark** on a distributed cluster.

---

## Dataset

- **Source:** UCI Machine Learning Repository — bank-full.csv
- **Records:** 45,211
- **Features:** 16 predictors + 1 target variable (`Label`: yes / no)
- **Storage:** HDFS

---

## Workflow

1. Data loading and type casting
2. Exploratory data analysis (EDA)
3. Data cleaning and outlier removal
4. Class balancing via oversampling
5. Encoding and feature vector construction
6. Model training and evaluation

---

## Models Evaluated

| Model | AUC-ROC |
|:------|:-------:|
| Gradient Boosted Tree | 0.790 |
| Random Forest | 0.770 |
| Logistic Regression | 0.766 |
| Support Vector Machine | 0.758 |
| Decision Tree | 0.593 |

**Best model:** Gradient Boosted Tree with AUC-ROC of 0.790.

---

## Requirements

- Apache Spark 3.x / PySpark
- Python 3.8+
- pandas, numpy, matplotlib, seaborn, scikit-learn
