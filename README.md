# 💳 Credit Card Fraud Detection System

An end-to-end machine learning project for detecting fraudulent credit card transactions using traditional ML models and deep learning approaches.

---

## 📌 Problem Statement

Credit card fraud detection is a highly imbalanced classification problem where fraudulent transactions represent a very small fraction of the dataset.

The main objective is maximizing fraud detection (recall) while controlling false positives.

---

## 📊 Dataset

The dataset is not included in this repository due to GitHub file size limitations (100MB max per file).

You can download it from Kaggle:

https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

After downloading, place the creditcard.csv file inside the data/ folder.

### Dataset Characteristics

- Fraud ratio ≈ 0.17%
- Highly imbalanced binary classification
- Structured tabular features
- Independent transactions (no sequential dependency)

Accuracy is misleading in this scenario.  
ROC-AUC and PR-AUC are more reliable metrics.

---

## 🧠 Models Implemented

### 1️⃣ Logistic Regression

- ROC-AUC ≈ 0.957
- Fraud Recall ≈ 0.64

Strong linear baseline.

---

### 2️⃣ Random Forest (Baseline & Tuned)

Baseline:
- ROC-AUC ≈ 0.956
- PR-AUC ≈ 0.859

Tuned:
- ROC-AUC ≈ 0.976
- PR-AUC ≈ 0.858
- Fraud Recall ≈ 0.93 (after threshold tuning)

Best overall performer.

---

### 3️⃣ LSTM

- ROC-AUC ≈ 0.46
- PR-AUC ≈ 0.002

Underperformed due to lack of sequential structure in data.

---

## 📈 Model Comparison

### Logistic Regression
Baseline linear model.
ROC-AUC ≈ 0.957
![Logistic ROC](images/5.png)

### Tuned Random Forest (Best Model)
ROC-AUC ≈ 0.976  
PR-AUC ≈ 0.859
![Tuned RF ROC](images/3.png)

![Tuned RF PR](images/4.png)

### LSTM Experiment
Deep learning model tested on tabular data.

ROC-AUC ≈ 0.46  
PR-AUC ≈ 0.002

![LSTM ROC](images/2.png)

![LSTM Training Metrics](images/1.png)

| Model               | ROC-AUC | PR-AUC | Fraud Recall |
|---------------------|---------|--------|--------------|
| Logistic Regression | 0.957   | -      | ~0.64        |
| Random Forest       | 0.976   | 0.858  | 0.93         |
| LSTM                | 0.462   | 0.002  | Not reliable |

## Final Decision

Tuned Random Forest with optimized threshold was selected 
due to superior discrimination performance and fraud recall.
---

## 🎯 Key Learnings

- Accuracy is misleading in imbalanced datasets.
- ROC-AUC & PR-AUC are more informative.
- Threshold tuning enables business optimization.
- Tree-based models outperform deep learning on tabular fraud data.

---

## 🏆 Final Model

🔥 Tuned Random Forest with optimized threshold

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- PyTorch
- Matplotlib

---

## 👩‍💻 Author

Beyza Ece Deniz  
Software Engineer | AI & Data Enthusiast