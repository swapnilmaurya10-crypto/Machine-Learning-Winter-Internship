# Week 1: Explore a Dataset — Titanic EDA

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/swapnilmaurya10-crypto/Machine-Learning-Winter-Internship/blob/main/Week1/Week1_Explore_Dataset.ipynb)

**Program:** Machine Learning Winter Internship (YuvaIntern)  
**Objective:** Load and understand a dataset with `pandas`, summarize supervised vs. unsupervised learning from an online article, visualize findings with 4 charts, and submit a 2–3 page report.

## Contents
- [`Week1_Explore_Dataset.ipynb`](./Week1_Explore_Dataset.ipynb) — Google Colab notebook with code, outputs, and charts
- [`titanic.csv`](./titanic.csv) — Titanic passenger dataset (`891 rows × 12 columns`)
- [`Week1_Explore_a_Dataset_Report.docx`](./Week1_Explore_a_Dataset_Report.docx) — 3-page submission report
- [`charts/`](./charts) — Four high-resolution `matplotlib`/`seaborn` visualizations
- [`screenshots/`](./screenshots) — Notebook execution screenshots

## Reading Summary (~150 words)
- **Article Read:** [IBM Think — What is Machine Learning?](https://www.ibm.com/think/topics/machine-learning)

Supervised and unsupervised learning are two foundational approaches in machine learning, differing primarily in whether training data contains labeled outcomes. In supervised learning, the algorithm trains on paired input–output examples where the correct answer is already known. It learns a mapping from features to targets so it can accurately predict outcomes on unseen data, typically for classification or regression tasks. Two real-world examples are **email spam filtering**, where emails labeled "spam" or "not spam" train a classifier to sort incoming messages, and **house price prediction**, where historical property attributes paired with sale prices help estimate market values.

In contrast, unsupervised learning works exclusively with unlabeled data. Without predefined target answers, the algorithm independently explores inputs to discover hidden patterns, groupings, or underlying structure. Two real-world examples are **customer segmentation**, where retailers cluster shoppers by purchasing behavior for targeted marketing, and **anomaly detection**, where banks identify unusual credit card transactions that deviate from normal spending patterns.

## Key Dataset Highlights
- **Shape:** `891` rows × `12` columns (`0` duplicate rows)
- **Missing Values:** `Cabin` (`687`, `77.10%`), `Age` (`177`, `19.87%`), `Embarked` (`2`, `0.22%`)
- **Survival Rate:** `38.38%` overall (`74.20%` female vs. `18.89%` male)
- **Age:** mean `29.70 yrs`, median `28.00 yrs`, range `0.42–80.00 yrs`
- **Fare:** mean `£32.20`, median `£14.45`, max `£512.33`

## Visualizations

| Chart | One-Line Insight |
| :--- | :--- |
| ![Age Histogram](./charts/chart1_age_histogram.png) | Shows a right-skewed age distribution peaking among young adults (20–30 years), with passengers spanning infants to seniors. |
| ![Survival Rate by Class and Sex](./charts/chart2_survival_by_sex_pclass.png) | Reveals markedly higher survival rates for females and first-class passengers compared with males and third-class passengers. |
| ![Fare Boxplot](./charts/chart3_fare_boxplot.png) | Highlights large ticket fare disparities across classes, with first-class fares widely spread and containing high-value outliers. |
| ![Correlation Heatmap](./charts/chart4_correlation_heatmap.png) | Shows negative correlation between `Pclass` and `Survived` (−0.34) and positive correlation between `Fare` and `Survived` (+0.26). |
