# Chronic Kidney Disease (CKD) Analysis Using Machine Learning

## 📌 Project Overview

This project focuses on analyzing Chronic Kidney Disease (CKD) using Machine Learning techniques. The objective is to identify patterns in clinical patient data, group patients based on similarities, and predict the likelihood of CKD.

The project combines **Dimensionality Reduction, Clustering, Classification, and Explainable AI (XAI)** to understand patient data and make machine learning predictions more interpretable.

## 🎯 Objectives

- Analyze clinical data to identify patterns associated with Chronic Kidney Disease.
- Reduce data complexity using Principal Component Analysis (PCA).
- Group similar patients using K-Means Clustering.
- Build machine learning classification models to predict CKD.
- Interpret model predictions using SHAP (SHapley Additive exPlanations).

## 📊 Dataset

- Number of patient records: 400
- Number of clinical features: 24
- Data includes clinical attributes relevant to kidney health.
- The dataset is used for preprocessing, clustering, and classification.

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Handled missing or inconsistent values.
- Prepared clinical features for machine learning.
- Applied necessary data transformations.

### 2. Dimensionality Reduction – PCA

Principal Component Analysis (PCA) is used to reduce the number of dimensions in the dataset while retaining important information.

It helps simplify complex clinical data and makes it easier to visualize patterns.

### 3. Clustering – K-Means

K-Means Clustering groups patients based on similarities in their clinical characteristics.

This helps identify different patient groups and observe patterns between CKD and non-CKD cases.

### 4. Machine Learning Classification

The following algorithms are used for classification:

- **Random Forest:** Combines multiple decision trees to improve prediction performance.
- **XGBoost:** Uses boosting techniques to build an efficient predictive model.
- **Logistic Regression:** Estimates the probability of a patient belonging to a particular class.

Model performance is evaluated using:

- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-Score

### 5. Explainable AI – SHAP

SHAP (SHapley Additive exPlanations) is used to explain machine learning predictions.

It helps identify which clinical features contribute to a model's predictions and how they influence the output.

This makes the model more interpretable instead of treating its predictions as a black box.

## 📈 Key Visualizations

The project includes visualizations to understand the analysis:

- PCA visualization for dimensionality reduction.
- K-Means clustering visualization.
- Comparison of CKD and non-CKD patient distributions.
- Confusion matrices for classification models.
- SHAP plots for feature importance and model explainability.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn
- **Machine Learning:** Random Forest, XGBoost, Logistic Regression
- **Dimensionality Reduction:** PCA
- **Clustering:** K-Means
- **Explainable AI:** SHAP
- **Data Visualization:** Matplotlib, Seaborn

## 📂 Project Structure

```text
CKD-Analysis/
│
├── dataset/
│   └── ckd_dataset.csv
│
├── notebooks/
│   └── CKD_Analysis.ipynb
│
├── visualizations/
│
├── presentation/
│   └── CKD_Project_Presentation.pptx
│
└── README.md
```

*Note: Update the folder and file names according to your actual GitHub repository.*

## 🚀 Future Scope

- Integration of larger and more diverse clinical datasets.
- Exploring advanced machine learning and deep learning models.
- Developing a web-based interface for easier interaction.
- Improving model interpretability through additional Explainable AI techniques.

## 👥 Project Contributors

This project was developed as a team-based academic minor project.

**My Contribution:**
- Worked on the methodology section.
- Implemented and explored PCA for dimensionality reduction.
- Worked on K-Means clustering.
- Analyzed and interpreted clustering visualizations.

## ⚠️ Disclaimer

This project is developed for academic and educational purposes. Its predictions are not intended to replace professional medical diagnosis or clinical decision-making.

---

**Project:** Chronic Kidney Disease Analysis Using Machine Learning  
**Domain:** Machine Learning | Healthcare Analytics | Explainable AI
