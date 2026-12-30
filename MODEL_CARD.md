# Model Card: Breast Cancer Classification

## 1. Model Identification

| Attribute | Details |
|---|---|
| Model Name | Breast Cancer Classification Model |
| Selected Algorithm | Logistic Regression |
| Task | Binary Classification |
| Framework | Scikit-learn |
| Development Environment | Google Colab |
| Model Status | Educational Prototype |

## 2. Intended Use

The model is designed to classify diagnostic samples into benign and malignant categories based on numerical features.

Its intended purpose is educational experimentation, algorithm comparison, and understanding classification performance.

It is not designed for clinical diagnosis, patient screening, or treatment decisions.

## 3. Data Provenance

**Dataset:** Breast Cancer Wisconsin Diagnostic Dataset

**Source:** Scikit-learn built-in dataset

**Dataset Characteristics:**
- 569 observations
- 30 numerical input features
- 357 benign samples
- 212 malignant samples

The features describe characteristics of cell nuclei extracted from digitized fine needle aspirate images.

**Target Encoding:**
- 0: Benign
- 1: Malignant

## 4. Training Methodology

The dataset was divided into:
- 80% training data
- 20% testing data

Stratified splitting was used to preserve class proportions.

StandardScaler was applied within the Logistic Regression pipeline.

Four algorithms were evaluated:
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

A classification threshold of 0.25 was selected using 5-fold cross-validation on the training data.
It is the highest tested threshold with a recall of at least 0.98, which limits false alarms while keeping missed malignant cases low. 
The test set was not used to choose it.

## 5. Performance Evaluation

The selected Logistic Regression model achieved the following results on the held-out test dataset:

| Metric | Result |
|---|---:|
| Precision | 91.11% |
| Recall | 97.62% |
| F1-score | 94.25% |
| ROC-AUC | 99.54% |

### Confusion Matrix

| Actual / Predicted | Benign | Malignant |
|---|---:|---:|
| Benign | 68 | 4 |
| Malignant | 1 | 41 |

## 6. Error Analysis

**False Negatives: 1**

An actual malignant sample was classified as benign.

**False Positives: 4**

Actual benign samples were classified as malignant.
A false negative is far more costly than a false positive: it can delay the treatment of cancer, while a false positive usually leads to further testing.
This is why the threshold was lowered from 0.5 to 0.25.



## 7. Limitations and Risks

- The dataset is relatively small.
- The dataset may not represent all patient populations.
- The model does not use complete patient histories or other clinical information.
- External clinical validation has not been performed.
- Performance on this dataset does not guarantee generalization to real-world data.
- Classification threshold changes affect the balance between precision and recall.
- Incorrect predictions could have serious consequences if interpreted as medical advice.

## 8. Fairness and Ethical Considerations

The available dataset does not establish that the model performs equally across all demographic groups.

Further subgroup evaluation would be necessary before making fairness claims.

The model should not be used to make independent healthcare decisions.

## 9. Future Improvements

- Test on independent datasets.
- Evaluate subgroup performance.
- Investigate probability calibration.
- Apply explainability methods such as SHAP.
- Conduct more extensive validation.
- Investigate threshold selection under different error-cost assumptions.

## 10. Disclaimer

This model is an educational prototype only. It has not been clinically validated and must not be used to diagnose, treat, or make medical decisions about individuals.
