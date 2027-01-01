# Week 3: Train Two Models — Logistic Regression vs. Random Forest

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/swapnilmaurya10-crypto/Machine-Learning-Winter-Internship/blob/main/Week3/Week3_Train_Two_Models.ipynb)

**Program:** Machine Learning Winter Internship (YuvaIntern)  
**Objective:** Train two classification models (Logistic Regression and Random Forest) on the prepared Titanic dataset from Week 2, evaluate both using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices, compare them in a table, justify which model is better, and submit a 2–3 page Word report with code, results table, and Colab link.

## Contents
- [`Week3_Train_Two_Models.ipynb`](./Week3_Train_Two_Models.ipynb) — Google Colab notebook training & evaluating both models
- [`Week3_Train_Two_Models_Report.docx`](./Week3_Train_Two_Models_Report.docx) — 3-page submission report with code, results table, live Colab screenshots & charts
- [`results/model_comparison.csv`](./results/model_comparison.csv) — Exact side-by-side metrics table
- [`charts/`](./charts) — Confusion matrices, metrics bar chart, ROC curve, and Random Forest feature importance
- [`screenshots/`](./screenshots) — Live Google Colab execution screenshots

## Results Comparison Table (Unseen Test Set: 179 Rows)

| Metric | Logistic Regression | Random Forest (`max_depth=6`) | Better |
| :--- | :---: | :---: | :--- |
| **Test Accuracy** | `80.45%` | `80.45%` | Tie |
| **Precision (`Survived=1`)** | `79.31%` | **`84.00%`** | Random Forest |
| **Recall (`Survived=1`)** | **`66.67%`** | `60.87%` | Logistic Regression |
| **F1-Score (`Survived=1`)** | **`0.7244`** | `0.7059` | Logistic Regression |
| **ROC-AUC** | **`0.8437`** | `0.8428` | Logistic Regression |
| **5-Fold CV Accuracy (Train)** | `79.64%` | **`82.60%`** | Random Forest |
| **Train Accuracy** | `80.76%` | `87.08%` | — (smaller gap = less overfitting) |
| **Confusion Matrix `[[TN, FP], [FN, TP]]`** | `[[98, 12], [23, 46]]` | `[[102, 8], [27, 42]]` | — |

## Verdict: Which Model Is Better and Why?
Both models tied on **test accuracy (`80.45%`)**, correctly predicting 144 out of 179 unseen passengers. However, **Logistic Regression is slightly better overall for this dataset right now** because it achieves a higher **F1-score (`0.7244` vs. `0.7059`)**, higher **Recall (`66.67%` vs. `60.87%`)**, slightly higher **ROC-AUC (`0.8437` vs. `0.8428`)**, simpler interpretability, and virtually zero overfitting (`80.76%` train vs. `80.45%` test). Meanwhile, **Random Forest** achieved higher **Precision (`84.00%`)** and **5-fold CV accuracy (`82.60%`)**, showing mild overfitting (`87.08%` train vs. `80.45%` test) and strong upside with hyperparameter tuning.
