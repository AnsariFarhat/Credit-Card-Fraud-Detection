Credit Card Fraud Detection
Project Overview
Credit Card Fraud Detection is a Machine Learning project that identifies fraudulent credit card transactions using classification algorithms.

The project focuses on detecting suspicious transactions while reducing false declines of legitimate transactions.
Objectives
- Analyze credit card transaction data.
- Identify fraudulent and legitimate transactions.
- Handle imbalanced data using SMOTE and ADASYN.
- Build Machine Learning classification models.
- Compare model performance.
- Optimize classification thresholds.
- Analyze false positives and false negatives.
Dataset
The project uses the Credit Card Fraud Detection dataset containing anonymized transaction details.

Target Variable:
- 0 – Legitimate transaction
- 1 – Fraudulent transaction
Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
Project Workflow
1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Data Preprocessing
6. Feature Scaling
7. Train-Test Splitting
8. Handling Imbalanced Data using SMOTE and ADASYN
9. Model Training
10. Model Evaluation
11. Threshold Optimization
12. Financial Impact Analysis
Machine Learning Algorithms
- Logistic Regression
- Random Forest Classifier
Imbalanced Data Handling
Two oversampling techniques are used:

SMOTE: Generates synthetic minority-class samples to balance the dataset.

ADASYN: Generates synthetic samples based on the learning difficulty of minority-class examples.
Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Precision-Recall AUC
- Confusion Matrix
- Precision-Recall Curve
Threshold Optimization
Different classification thresholds are compared to understand the trade-off between fraud detection and false declines.
Financial Impact Analysis
The project analyzes:
- False Positive transactions.
- False Negative transactions.
- Legitimate transactions incorrectly flagged.
- Fraudulent transactions missed by the model.
Conclusion
This project demonstrates how Machine Learning techniques can be used to detect fraudulent credit card transactions. By comparing classification algorithms and applying resampling techniques, the project explores ways to improve fraud detection while minimizing incorrect transaction flags.
