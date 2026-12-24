# Week 2: Prepare the Data — Titanic Preprocessing Pipeline

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/swapnilmaurya10-crypto/Machine-Learning-Winter-Internship/blob/main/Week2/Week2_Prepare_the_Data.ipynb)

**Program:** Machine Learning Winter Internship (YuvaIntern)  
**Objective:** Clean missing values, encode text columns into numbers, scale numerical columns, split 80/20 into train/test sets (preventing data leakage), explain why we test on unseen data (~80 words), justify the top 5 features, and submit a 2–3 page Word report with code, screenshots, and Colab link.

## Contents
- [`Week2_Prepare_the_Data.ipynb`](./Week2_Prepare_the_Data.ipynb) — Google Colab notebook with complete leak-free preprocessing pipeline and visualizations
- [`Week2_Prepare_the_Data_Report.docx`](./Week2_Prepare_the_Data_Report.docx) — 3-page submission report with code, live Colab screenshots, and charts
- [`data/`](./data) — Prepared `titanic_train_prepared.csv` (712 rows) and `titanic_test_prepared.csv` (179 rows)
- [`charts/`](./charts) — Before/after scaling comparison, stratified 80/20 split chart, and feature correlation chart
- [`screenshots/`](./screenshots) — Live Google Colab execution screenshots

## Preprocessing Steps (One Line Each)
| Step | Action | One-Line Explanation |
| :--- | :--- | :--- |
| Drop Sparse/ID Columns | Drop `Cabin`, `PassengerId`, `Name`, `Ticket` | Removes a 77.1%-missing column and non-numeric identifiers/free text that do not generalize directly. |
| Train–Test Split (80/20) | Stratified split (`test_size=0.20`, `random_state=42`) | Separates data before fitting preprocessors to prevent leakage and keep the target class ratio identical. |
| Impute `Age` | Median fill (fit on `X_train`) | Replaces 177 missing ages robustly without being distorted by extreme values or test data. |
| Impute `Embarked` | Mode fill (fit on `X_train`) | Replaces 2 missing embarkation ports with the most frequent port (`S`, Southampton). |
| Label Encoding (`Sex`) | Map `male → 0`, `female → 1` | Converts a binary categorical column into a single clean numeric column. |
| One-Hot Encoding (`Embarked`) | `pd.get_dummies(..., drop_first=True)` | Creates binary indicator columns (`Embarked_Q`, `Embarked_S`) without inventing false order or multicollinearity. |
| Feature Scaling | `StandardScaler` on `Age`, `Fare`, `SibSp`, `Parch` | Centers numeric features at mean ≈ 0 and std ≈ 1 (fit on train only) so large scales like `Fare` do not dominate models. |

## Why We Test on Unseen Data (~80 words)
Testing on unseen data measures how well a model generalizes to new, real-world examples instead of simply memorizing the training set. If we evaluate a model on the same data it learned from, it can appear overly accurate due to overfitting—capturing noise rather than true patterns. Holding out a separate 20% test set provides an honest, unbiased estimate of future performance, helping us compare models fairly and detect overfitting early before deploying the model to real users.
