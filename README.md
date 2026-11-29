# Machine Learning Classification Models Comparison

## Student Information

- **Student Name:** Dudi Tulasiram
- **BITS ID:** 2026CT05029
- **Course:** Machine Learning (S1-26_AMLCCZG565)

---

# Problem Statement

The objective of this project is to perform income classification using the Adult Census Income Dataset. Multiple machine learning classification algorithms are implemented and compared using standard performance evaluation metrics.

---

# Dataset Description

- **Dataset Name:** Adult Census Income Dataset
- **Source:** https://archive.ics.uci.edu/ml/datasets/adult
- **Target Variable:** income

## Classes

- <=50K
- >50K

## Dataset Characteristics

- More than 48,000 records
- 14 input features
- Combination of numerical and categorical attributes
- Missing values present
- Class imbalance present

## Reason for Choosing Dataset

- Real-world dataset
- Suitable for binary classification
- Includes numerical and categorical features
- Contains missing values requiring preprocessing
- Meets assignment requirements

---

# Data Preprocessing

The following preprocessing techniques were applied:

- Missing value treatment
- Duplicate record removal
- One-Hot Encoding for categorical features
- Standard Scaling for numerical features
- Stratified Train-Test Split (80:20)
- Fixed Random Seed (42)

---

# Models Implemented

1. Logistic Regression
2. Decision Tree Classifier
3. K-Nearest Neighbors (KNN)
4. Gaussian Naive Bayes
5. Random Forest Classifier

---

# Evaluation Metrics

The following evaluation metrics were used:

- Accuracy
- AUC (Area Under ROC Curve)
- Precision
- Recall
- F1 Score
- Matthews Correlation Coefficient (MCC)

---

# Model Comparison Results

| Model | Accuracy | AUC | Precision | Recall | F1 Score | MCC |
|---------|---------|---------|---------|---------|---------|---------|
| Logistic Regression | 0.8502 | 0.9004 | 0.7344 | 0.5925 | 0.6558 | 0.5668 |
| Decision Tree | 0.8099 | 0.7407 | 0.6052 | 0.6071 | 0.6062 | 0.4809 |
| K-Nearest Neighbors (KNN) | 0.8274 | 0.8510 | 0.6618 | 0.5804 | 0.6184 | 0.5094 |
| Gaussian Naive Bayes | 0.5244 | 0.7218 | 0.3305 | 0.9496 | 0.4904 | 0.3142 |
| Random Forest | 0.8467 | 0.8925 | 0.7149 | 0.6046 | 0.6551 | 0.5607 |

---

# Performance Observations

### Logistic Regression
- Achieved the highest accuracy of 85.02%.
- Strong baseline model for structured tabular data.

### Decision Tree
- Easy to interpret.
- Slightly lower performance due to tendency to overfit.

### K-Nearest Neighbors (KNN)
- Competitive performance.
- Computationally expensive during prediction.

### Gaussian Naive Bayes
- Highest Recall.
- Lower Accuracy because of feature independence assumptions.

### Random Forest
- Excellent overall performance.
- Strong balance across Accuracy, Precision, Recall, F1 Score, and MCC.
- Robust ensemble learning approach.

---

# Conclusion

The machine learning models were successfully implemented and compared on the Adult Census Income Dataset.

- Logistic Regression achieved the highest Accuracy (85.02%).
- Random Forest demonstrated consistently strong performance across all evaluation metrics.
- Naive Bayes achieved the highest Recall.
- Ensemble methods such as Random Forest provide robust prediction performance for tabular datasets.

---

# Files Included

- ML_Assignment_Cognizant.ipynb
- adult.csv
- test_data.csv
- model_comparison_results.csv
- requirements.txt
- README.md

---

# Repository Structure

```text
ML-Assignment-2-Cognizant/
│
├── ML_Assignment_Cognizant.ipynb
├── adult.csv
├── test_data.csv
├── model_comparison_results.csv
├── requirements.txt
└── README.md
```

---

# Requirements

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
```

---

# GitHub Repository

https://github.com/2026ct05029-bot/ML-Assignment-2-Cognizant
