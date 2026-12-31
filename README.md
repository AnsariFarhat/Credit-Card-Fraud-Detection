# 💳 Credit Card Fraud Detection Using Machine Learning

<p align="center">
  <strong>An ML-based approach to identifying fraudulent credit card transactions using classification algorithms and imbalance-handling techniques.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Classification-orange" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" />
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-yellow?logo=googlecolab" />
</p>

## 📌 Overview

Credit card fraud is a major challenge in digital financial transactions. Detecting fraudulent activities accurately is important for protecting customers and reducing financial risks.

This project develops a Machine Learning-based fraud detection system that classifies credit card transactions as either legitimate or fraudulent.

The project explores the challenges of highly imbalanced transaction data and compares different classification models using original and resampled training datasets.

## 🎯 Project Objectives

- Analyze credit card transaction data using Exploratory Data Analysis (EDA).
- Identify patterns in legitimate and fraudulent transactions.
- Handle class imbalance using SMOTE and ADASYN.
- Build classification models using Logistic Regression and Random Forest.
- Compare model performance using multiple evaluation metrics.
- Optimize classification thresholds to balance fraud detection and false declines.
- Analyze false-positive and false-negative predictions.

## 📂 Dataset

The project uses the Credit Card Fraud Detection dataset containing anonymized credit card transactions.

**Dataset characteristics:**
- Transaction time
- Transaction amount
- Anonymized numerical features (V1–V28)
- Class (target variable)

**Target Variable:**

| Class | Description |
|---|---|
| 0 | Legitimate Transaction |
| 1 | Fraudulent Transaction |

The dataset is highly imbalanced, with fraudulent transactions representing a very small proportion of the total records.

**Dataset file:** `creditcard.csv`

The CSV file needs to be uploaded when running the notebook in Google Colab.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| NumPy | Numerical operations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Imbalanced-learn | Handling class imbalance |

## ⚙️ Project Workflow

**1. Data Loading and Understanding**
- Load the credit card transaction dataset.
- Inspect dataset structure, columns and data types.
- Check missing values and duplicate records.

**2. Exploratory Data Analysis (EDA)**
- Analyze legitimate and fraudulent transaction distributions.
- Visualize transaction amount distributions.
- Compare transaction amounts across classes.

**3. Data Preprocessing**
- Remove duplicate records.
- Separate independent features and target variable.
- Split data into training and testing sets.
- Apply StandardScaler to the Time and Amount features.

**4. Handling Imbalanced Data**

Two oversampling techniques are implemented:

- **SMOTE:** Generates synthetic samples of the minority class using neighboring observations.
- **ADASYN:** Generates synthetic minority-class samples with greater emphasis on difficult-to-learn observations.

Both techniques are applied only to the training dataset.

**5. Model Development**

Six model configurations are trained and compared:

| Algorithm | Training Data |
|---|---|
| Logistic Regression | Original |
| Logistic Regression | SMOTE |
| Logistic Regression | ADASYN |
| Random Forest | Original |
| Random Forest | SMOTE |
| Random Forest | ADASYN |

**6. Model Evaluation**
- Compare classification performance.
- Generate confusion matrices.
- Analyze Precision-Recall curves.
- Evaluate the effect of class imbalance.

**7. Threshold Optimization**
- Test multiple classification thresholds.
- Compare precision, recall and F1-score.
- Examine the trade-off between fraud detection and false declines.

**8. Financial Impact Analysis**
- Analyze false-positive transactions.
- Analyze false-negative transactions.
- Calculate transaction amounts associated with prediction errors.

## 📊 Evaluation Metrics

The following metrics are used to evaluate the classification models:

| Metric | Purpose |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Correctness of predicted fraud cases |
| Recall | Ability to detect actual fraud cases |
| F1-Score | Balance between precision and recall |
| PR-AUC | Precision-Recall performance |
| Confusion Matrix | Analysis of correct and incorrect predictions |

**Why Precision and Recall?**

In fraud detection, accuracy alone is not sufficient because the dataset is highly imbalanced.

Recall helps measure how many fraudulent transactions are detected, while precision helps measure how many flagged transactions are actually fraudulent.

## 📈 Key Visualizations

The notebook includes:

- Fraud vs. legitimate transaction distribution.
- Transaction amount distribution.
- Transaction amount comparison by class.
- Class distribution after SMOTE.
- Model performance comparison.
- Confusion matrices for all model configurations.
- Precision-Recall curves.
- Classification threshold comparison.

## 🚀 How to Run the Project

**Step 1:** Clone this repository.

```bash
git clone https://github.com/YOUR-USERNAME/Credit-Card-Fraud-Detection.git
```

**Step 2:** Open the project notebook in Google Colab.

**Step 3:** Install the required package.

```python
!pip install imbalanced-learn
```

**Step 4:** Upload the `creditcard.csv` dataset when prompted.

**Step 5:** Execute the notebook cells sequentially.

**Step 6:** Review the generated visualizations, evaluation metrics and model comparisons.

## 📁 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── Credit_Card_Fraud_Detection_Final.ipynb
├── README.md
└── creditcard.csv
```

*Note: The dataset can be kept locally or uploaded separately rather than committed to GitHub.*

## 🔍 Important Considerations

- SMOTE and ADASYN are applied only to training data to prevent test-set leakage.
- All models are evaluated on the original test dataset.
- The Random Forest with SMOTE is used as the current candidate for threshold analysis; it is not automatically assumed to be the best-performing model.
- Financial impact calculations represent transaction amounts associated with prediction errors, not confirmed financial losses.
- Final model selection should be based on actual evaluation results and the costs of false positives and false negatives.

## 🏁 Conclusion

This project demonstrates the application of Machine Learning in credit card fraud detection.

By combining data analysis, class imbalance handling, classification algorithms and threshold optimization, the project explores different approaches to identifying fraudulent transactions.

The comparison of Logistic Regression and Random Forest models provides insight into their performance under different training conditions and highlights the importance of precision, recall and PR-AUC when working with imbalanced datasets.

## 👩‍💻 Author

**Farhat Chandbabu Ansari**

Artificial Intelligence & Machine Learning Student

---

⭐ If you find this project interesting, consider giving the repository a star!
