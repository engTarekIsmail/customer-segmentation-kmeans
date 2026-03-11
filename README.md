# 🛍️ Customer Segmentation using Unsupervised Machine Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=flat&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

> A Capstone Project applying **K-Means Clustering** to segment mall customers based on their demographics and spending behavior.

---

## 📌 Project Overview

This project uses **Descriptive Data Mining** to perform customer segmentation on mall customer data. By grouping customers into distinct clusters, businesses can better understand their audience and tailor marketing strategies accordingly.

---

## 📊 Dataset

| Feature | Description |
|---|---|
| `Gender` | Customer gender (Male / Female) |
| `Age` | Customer age |
| `Annual Income (k$)` | Annual income in thousands of dollars |
| `Spending Score (1-100)` | Score assigned based on customer behavior and spending nature |

> **Note:** `CustomerID` was dropped as it provides no predictive value.

---

## 🔧 Tech Stack

- **Python 3**
- **Pandas** — Data manipulation
- **NumPy** — Numerical operations
- **Matplotlib / Seaborn** — Data visualization
- **Scikit-Learn** — K-Means Clustering

---

## 🚀 Workflow

1. **Data Loading & Exploration** — Understanding the dataset structure
2. **Data Preprocessing** — Dropping irrelevant columns, encoding categorical variables
3. **Elbow Method** — Finding the optimal number of clusters
4. **K-Means Clustering** — Fitting the model with `k-means++` initialization
5. **Visualization** — Plotting clusters with distinct colors

---

## 📈 Elbow Method

Used to determine the optimal number of clusters (K) by plotting inertia vs. number of clusters.

```python
K_Range = range(2, 11)
inertia = []

for i in K_Range:
    kmeans = KMeans(n_clusters=i, init="k-means++", random_state=42)
    kmeans.fit(x)
    inertia.append(kmeans.inertia_)

sns.lineplot(x=K_Range, y=inertia)
```

---

## 🎯 Clustering Results

```python
colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7']

for i in range(n_clusters):
    plt.scatter(x[y_prediction == i, 0],
                x[y_prediction == i, 1],
                c=colors[i], label=f'Cluster {i+1}',
                s=80, alpha=0.7, edgecolors='white')
```

---

## 📁 Project Structure

```
customer-segmentation-kmeans/
│
├── README.md
├── customer_segmentation.ipynb
├── data/
│   └── mall_customers.csv
└── images/
    ├── elbow_curve.png
    └── clusters.png
```

---

## 🙋 Author

Made with ❤️ as part of a Capstone Project in Unsupervised Machine Learning.
