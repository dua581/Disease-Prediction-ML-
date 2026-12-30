# Breast Cancer Prediction Using Machine Learning

# Project Overview

This project focuses on developing and evaluating machine learning models for breast cancer classification using the Breast Cancer Wisconsin Diagnostic dataset.

The objective is to classify tumors as Benign or Malignant using diagnostic features and compare different machine learning algorithms.

Special attention is given to malignant recall because false-negative predictions are particularly important in a medical screening context.

# Dataset

# Dataset: Breast Cancer Wisconsin Diagnostic

 # Source: Scikit-learn built-in dataset

# Total samples: 569

# Features: 30 numerical features

# Target classes: Benign and Malignant

# Target encoding: 0 = Benign, 1 = Malignant

The dataset is loaded directly through Scikit-learn, so no external CSV file is required.

# Machine Learning Models

The following models were implemented and compared:

Logistic Regression

Decision Tree

Random Forest

XGBoost

# Project Workflow

Dataset loading and exploration

Data distribution and correlation analysis

Feature and target separation

Stratified train-test split

Model training and comparison

Performance evaluation

Confusion matrix analysis

False-negative analysis

Classification threshold selection

Feature importance analysis using XGBoost

# Evaluation Metrics

The models were evaluated using:

Accuracy

Precision

Recall

F1-score

ROC-AUC

Confusion Matrix
Models compared (threshold 0.5, test set)
| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0.976 | 0.952 | 0.964 | 0.995 |
| Decision Tree | 0.897 | 0.833 | 0.864 | 0.889 |
| Random Forest | 1.000 | 0.905 | 0.950 | 0.996 |
| XGBoost | 1.000 | 0.929 | 0.963 | 0.997 |
Key Observation

Threshold selection affects the balance between precision and recall. In this project, a lower threshold was selected to improve the detection of malignant cases.

False negatives are particularly important because an actual malignant case predicted as benign may be missed by the model.

# Repository Structure

Disease-Prediction-ML/
│
├── Disease_predictions.ipynb
├── README.md
└── MODEL_CARD.md

# How to Run

Open the notebook in Google Colab.

Run the installation and import cells.

Execute the notebook cells in order.

Review the model comparison, evaluation metrics, and visualizations.

The dataset is loaded directly from Scikit-learn.

# Tools and Technologies

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

XGBoost

Google Colab

GitHub

# Limitations

The dataset contains a limited number of samples.

The dataset does not represent every patient population.

The model has not been validated in a real clinical environment.

Results on this dataset do not guarantee performance on unseen real-world populations.

# Disclaimer

This project is developed for educational and research purposes only. It is not a medical diagnostic tool and must not be used to make clinical decisions or replace professional medical evaluation.
