# 📊 Column Transformer

## 📌 Project Overview

This project demonstrates the use of Column Transformer to preprocess a COVID toy dataset. Different transformations were applied to numerical and categorical columns in a single pipeline, making the preprocessing step efficient and organized.

Additionally, the project first shows the traditional (manual) way of performing preprocessing, and then implements the same transformations using Column Transformer for better efficiency and scalability.

---
## 🎯 Objectives

* To apply different preprocessing techniques on different columns
* To handle numerical and categorical data separately
* To build a clean and reusable preprocessing pipeline

---

## 🛠️ Tools & Libraries Used

* Python 🐍
* Pandas
* NumPy
* Scikit-learn

---

## 📂 Dataset

* Dataset: COVID Toy Dataset
* Description: Contains both numerical and categorical features related to COVID cases (e.g., age, gender, cough, etc.)

---

## ⚙️ What is Column Transformer?

Column Transformer is a utility in Scikit-learn that allows you to **apply different transformations to different columns** of a dataset in a single step.

---

## 📊 Transformations Applied

### 🔹 1. Numerical Data

* Applied scaling (e.g., StandardScaler / MinMaxScaler)
* Handled missing values (if any)

### 🔹 2. Categorical Data

* Applied encoding (One Hot Encoding / Ordinal Encoding)
* Converted categories into numerical format

---

## 🚀 Implementation

```python id="ct123"
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder, StandardScaler

ct = ColumnTransformer(transformers=[
    ('trf1',SimpleImputer(),['fever']),
     ('tnf2',OrdinalEncoder(categories=[['Mild','Strong']]),['cough']),
    ('tnf3',OneHotEncoder(sparse_output=False,drop='first'),['gender','city'])
],remainder='passthrough')

Transformer_train=Transformer.fit_transform(X_train)
Transformer_test=Transformer.transform(X_test)

---

## 🔍 Key Insights

* Different preprocessing steps can be applied in one pipeline
* Reduces manual work and code complexity
* Ensures consistent transformation during training and testing

---

## 📈 Advantages

* Clean and structured preprocessing
* Easy to integrate with Machine Learning pipelines
* Improves code reusability

---

## 📈 Conclusion

Column Transformer simplifies preprocessing by allowing multiple transformations in a single step. It is highly useful when working with datasets containing both numerical and categorical features.

---

## 🚀 Future Work

* Integrate Column Transformer with full ML pipeline
* Apply on real-world datasets
* Combine with feature scaling and encoding techniques
