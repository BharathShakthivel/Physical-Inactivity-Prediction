![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-Enabled-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

🏃 Predictive Modelling of Physical Inactivity in Irish Adults
📘 MSc Data Analytics Thesis – 2026

Dublin Business School

This repository contains the full implementation, modelling workflow, and documentation for my MSc thesis:
“Predictive Modelling of Physical Inactivity in Irish Adults Using National Survey Data”
The project applies supervised machine learning techniques to predict physical inactivity using nationally representative data from the Healthy Ireland Survey 2024.

🎯 Research Objective

Physical inactivity remains a major public health concern in Ireland.
This project investigates:
How effectively machine learning models can predict physical inactivity
Which socio-demographic, behavioural, and health factors are most predictive
The trade-off between predictive performance and interpretability
Subgroup performance and fairness across demographic categories

📊 Dataset

Source: Healthy Ireland Survey 2024
Sample Size: 7,398 respondents
Variables: 367 features
Target Variable: Binary classification (Inactive vs Active)
Class Imbalance: ~16.9% inactive, 83.1% active

⚠️ Due to data protection and licensing restrictions, the raw dataset is not publicly available.

🧠 Machine Learning Models Implemented

The following supervised classification models were evaluated:
Logistic Regression
Random Forest
XGBoost
Multi-Layer Perceptron (Neural Network)

Each model was tuned and evaluated using:

ROC-AUC
PR-AUC
F1-Score
Precision & Recall
Threshold Sensitivity Analysis

⚙️ Methodology Overview

The modelling pipeline included:

Data cleaning & preprocessing
Missing value handling
One-hot encoding
Feature scaling
Feature engineering (interaction & non-linear terms)
Feature selection (Mutual Information + Random Forest importance)
SMOTE for class imbalance handling
Stratified train-test split (75/25)
5-fold cross-validation
Hyperparameter optimisation (RandomizedSearchCV)
Fairness & subgroup analysis
SHAP-based model interpretability

🔍 Key Findings

Tree-based models captured non-linear interactions effectively.
Logistic Regression provided strong interpretability with competitive performance.
Model recall varied significantly depending on threshold selection.
Subgroup performance differed across age and education categories.
Interpretability (SHAP) was critical for public health applicability.

📈 Model Interpretability

Explainable AI techniques were implemented using:
SHAP (TreeSHAP & Linear SHAP)
Permutation Importance
Gain-based importance
Logistic Regression Odds Ratios

This ensured transparency and alignment with responsible AI principles in healthcare analytics.

⚖️ Fairness & Subgroup Analysis

Model performance was evaluated across:
Age categories
Education levels (ISCED classification)

This analysis highlighted variation in predictive accuracy across demographic groups.

🛠️ Tech Stack

Python 3.x
pandas
numpy
scikit-learn
XGBoost
imbalanced-learn (SMOTE)
SHAP
matplotlib
seaborn

📁 Project Structure

├── data_preprocessing/

├── feature_engineering/

├── model_training/

├── hyperparameter_tuning/

├── evaluation/

├── shap_analysis/

├── fairness_analysis/

├── thesis_document/

│   └── Physical_Inactivity_Prediction_Final_Thesis_Document.pdf

└── README.md

📄 Thesis Document

The full academic thesis document is available in this repository:
📎 Physical_Inactivity_Prediction_Final_Thesis_Document.pdf

🔐 Ethics & Data Protection

All data used were anonymised secondary survey data.
No personally identifiable information was accessed.
GDPR compliance and ethical research standards were followed.
The project is strictly predictive and does not infer causality.

🚀 Future Improvements

External validation on newer survey waves
Integration with longitudinal health data
Model calibration improvement
Deployment prototype for public health screening tools

👤 Author

Bharath Shakthivel Balaih Raveendran
MSc Data Analytics – Dublin Business School - 2026
