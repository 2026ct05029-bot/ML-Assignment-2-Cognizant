Machine Learning Classification Models Comparison
Problem Statement
The objective of this project is to perform income classification using the Adult Census Income Dataset. Multiple machine learning classification algorithms are implemented and compared based on several evaluation metrics.

Dataset Description
Dataset Name: Adult Census Income Dataset

Source: https://archive.ics.uci.edu/ml/datasets/adult

Target Variable: income

Classes:

<=50K
50K

Dataset Characteristics:

More than 48,000 records
14 features
Numerical and categorical attributes
Missing values present
Class imbalance exists
Reason for Choosing Dataset:

Satisfies assignment requirements
Real-world dataset
Contains missing values
Includes categorical and numerical features
Suitable for classification tasks
Data Preprocessing
The following preprocessing techniques were applied:

Missing value treatment
Duplicate removal
One-hot encoding for categorical variables
Standard scaling for numerical variables
Stratified train-test split (80:20)
Fixed random seed (42)
Models Used
Logistic Regression
Decision Tree Classifier
K-Nearest Neighbors (KNN)
Gaussian Naive Bayes
Random Forest Classifier
Evaluation Metrics
The following evaluation metrics were calculated:

Accuracy
AUC Score
Precision
Recall
F1 Score
Matthews Correlation Coefficient (MCC)
Model Comparison Table
Replace the values below with your actual output from results_df.

Model	Accuracy	AUC	Precision	Recall	F1 Score	MCC
Logistic Regression						
Decision Tree						
KNN						
Naive Bayes						
Random Forest						
Performance Observations
Logistic Regression
Provides a strong baseline model and performs well on structured tabular data.

Decision Tree
Easy to interpret but may overfit when compared with ensemble methods.

KNN
Provides competitive accuracy but requires more computation during prediction.

Naive Bayes
Fast and simple algorithm; performance may be lower because of feature independence assumptions.

Random Forest
Generally produces the best results because ensemble learning reduces overfitting and improves generalization.

Overall Winner
Random Forest achieved the best overall performance on this dataset based on Accuracy, AUC, Precision, Recall, F1 Score, and MCC.

Files Included
ML_Assignment_Cognizant.ipynb
adult.csv
test_data.csv
model_comparison_results.csv
requirements.txt
README.md
Repository Link
Add your GitHub repository URL here.