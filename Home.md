Welcome to the Banknote--authentication wiki!

# 🧾 Banknote Authentication: Project Overview

**Author**: Victoria Tanoh  
**Role**: Data Scientist – Finance & Audit Automation | Graph-Based Modeling

---

## 🎯 Project Objective

This project uses **logistic regression** to detect **forged banknotes** based on statistical features extracted from wavelet-transformed images. It is a compact, reproducible example of how **machine learning** can be used in **financial fraud detection** and **document authentication**.

---

## 📂 Dataset

- **Source**: UCI Machine Learning Repository  
- **ID**: 267 – Banknote Authentication Dataset  
- **Attributes**:
  - Variance
  - Skewness
  - Curtosis
  - Entropy
- **Target**:
  - `0` – Authentic banknote
  - `1` – Forged banknote

---

## ⚙️ Tools & Libraries

- `pandas`, `numpy` – Data manipulation
- `seaborn`, `matplotlib` – Data visualization
- `scikit-learn` – Model training, evaluation
- `ucimlrepo` – Automatic dataset download

---

## 🔍 Workflow Summary

1. **Fetch Data**  
   Automatically loads UCI dataset using `ucimlrepo`.

2. **Exploratory Data Analysis (EDA)**  
   Pairplot, correlation matrix.

3. **Preprocessing**  
   Train-test split + feature scaling.

4. **Modeling**  
   Logistic Regression with performance evaluation.

5. **Visualization**  
   2D PCA projection to visualize class separation.

---

## 📈 Results

- **Accuracy**: ~98%
- **Classifier**: Logistic Regression
- **Visual output**: PCA projection, correlation heatmap, EDA plots

---

## 🧠 Relevance to Finance

This project simulates real-world scenarios in:
- Document verification for audit trails
- Financial fraud detection pipelines
- Risk assessment systems using explainable models

---

## 👩🏾‍💻 About the Author

Victoria Tanoh is a data scientist with a focus on financial and audit automation. She builds graph- and statistics-driven models to extract actionable insights from complex datasets in agriculture, finance, and policy.

---

## 📫 Contact

- LinkedIn: [linkedin.com/in/victoriatanoh](https://linkedin.com/in/victoriatanoh)
- Email: victoria.tanoh@example.com
