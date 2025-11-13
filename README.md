# 🧩 Unsupervised Customer Segmentation – Mall Dataset
![Python](https://img.shields.io/badge/Python-3.11-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> A comparative study of **K-Means**, **Gaussian Mixture Models (GMM)**, and **HDBSCAN** for discovering behavioral clusters in mall customer data.  
> Focus: algorithmic behavior, parameter sensitivity, and interpretability in small-scale datasets.


This project explores **unsupervised learning techniques** to uncover customer groups in a mall dataset.  
The goal is to help optimize business decisions through **data-driven customer segmentation**.

---


## 🎯 Objective
Identify natural clusters of mall customers using various unsupervised algorithms and analyze the characteristics of each segment.

---

## 📊 Methods Used
| Algorithm | Type | Purpose |
|------------|------|----------|
| **K-Means** | Centroid-based | Baseline clustering, clear boundaries |
| **Gaussian Mixture Model (GMM)** | Probabilistic | Overlapping, soft clusters |
| **HDBSCAN** | Density-based | Auto-detects clusters + noise |

Evaluation metrics:
- **Silhouette Score**
- **BIC (for GMM)**
- Qualitative visualization (PCA projections)

---

## 🧠 Key Insights
- **6 meaningful clusters** found (based on K-Means).  
- Clusters separate mainly by **Income** and **Spending Score**.  
- **GMM** gave slightly softer, more realistic segment boundaries.  
- **HDBSCAN** captured dense zones but treated many points as noise (typical on small data).

| Algorithm | Silhouette Score | Notable Behavior |
|------------|-----------------|------------------|
| K-Means | 0.43 | Stable, clear segmentation |
| GMM | 0.40 | Soft overlaps, interpretable |
| HDBSCAN | 0.25 | High noise sensitivity |


### Interpretation (Business Context)
- Young, low-income, high-spending → *Impulsive youth segment*  
- High-income, high-spending → *Luxury shoppers*  
- High-income, low-spending → *Wealthy but cautious buyers*  
- Older, moderate-spending → *Conservative families*  

---

## 📁 Repository Structure

```bash
unsupervised_customer_segmentation/
│
├── data/
│   └── mall_customers.csv
│
├── notebooks/
│   └── unsupervised_experiments.ipynb
│
├── report/
│   └── clustering_summary.md
│
├── visuals/
│   └── elbow_plot.png
│   └── silhouette_plot.png
│   └── gmm_clusters.png
|   └── hdbscan_clusters.png
│
└── README.md

```

---

## 🧰 Tools & Libraries
- Python  
- scikit-learn  
- matplotlib / seaborn  
- hdbscan  
- pandas / numpy  

---

## 📈 Next Steps
- Add **Dimensionality Reduction (PCA, t-SNE, UMAP)** visualizations  
- Perform **Cluster Validation** (e.g., Adjusted Rand Index, ANOVA)  
- Summarize cluster stats and distributions

---


## 📄 Technical Report
For a detailed, research-oriented discussion of methodology, parameter tuning, and comparative analysis, see:

👉 [`report/clustering_summary.md`](./report/clustering_summary.md)

The report includes:
- Algorithmic design considerations  
- Hyperparameter tuning process (`n_clusters`, `min_samples`, `n_components`)  
- Evaluation metrics and interpretation  
- Reflections on clustering behavior across paradigms  

