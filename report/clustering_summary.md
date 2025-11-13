# Comparative Study of Clustering Algorithms for Unsupervised Customer Segmentation

### Abstract
This report presents a comparative analysis of three clustering algorithms — **K-Means**, **Gaussian Mixture Models (GMM)**, and **HDBSCAN** — applied to the Mall Customers dataset. The study investigates parameter sensitivity, cluster stability, and interpretability, providing insights into algorithmic behavior on small, unlabeled datasets.


# Objective
To evaluate and compare multiple unsupervised clustering techniques, focusing on their behavior, parameter sensitivity (e.g., `n_clusters`, `min_samples`, `n_components`), and resulting cluster structure.

The aim is to understand how algorithmic design choices affect cluster formation, stability, and interpretability in small, real-world datasets, and analyze behavioral patterns that could assist in operational or marketing decisions.

# Dataset
The Mall Customers dataset contains 200 observations with features including *Age*, *Gender*, *Annual Income*, and *Spending Score*. Its compact and interpretable structure makes it a suitable benchmark for evaluating clustering algorithms.

This dataset was chosen for its **low dimensionality**, **moderate feature diversity**, and **absence of labels**, which allow controlled experimentation with unsupervised learning techniques.

Preprocessing involved scaling all numerical features using `StandardScaler` to normalize their ranges and ensure fair distance-based comparisons across algorithms.

# Methods
Three clustering algorithms representing distinct paradigms were evaluated: **K-Means**, **Gaussian Mixture Models (GMM)**, and **HDBSCAN**.

Each algorithm was applied to a standardized version of the dataset, and hyperparameters were tuned using established selection criteria to balance interpretability and model fit.

- **K-Means**: The number of clusters (k) was determined empirically through Elbow and Silhouette analyses to balance intra-cluster compactness with inter-cluster separation.

- **GMM**: The number of mixture components (`n_components`) was optimized using the Bayesian Information Criterion (BIC), ensuring an adequate trade-off between likelihood and model complexity.

- **HDBSCAN**: Parameters such as `min_cluster_size` and `min_samples` were varied systematically to examine the algorithm’s sensitivity to density thresholds and its ability to automatically infer cluster structure.

Principal Component Analysis (PCA) was employed primarily for visualization and to evaluate how much structure could be retained in a two-dimensional projection.

Model quality was assessed using the **Silhouette Score**, complemented by a qualitative comparison of cluster geometry, separation, and stability across the three methods.

# Results
The experiments demonstrated that different clustering algorithms impose distinct assumptions about cluster shape and density, leading to varying performance outcomes.

Overall, the dataset exhibited a moderately distinct cluster structure - clear enough for partition-based methods like `K-Means` and `GMM` to identify multiple subgroups, yet not sharply separated, as reflected by moderate silhouette scores and the noise sensitivity observed in `HDBSCAN`.

1. **K-Means**

A silhouette score of approximately 0.43 was obtained with 6 clusters, showing reasonable visual separation.
The performance was primarily influenced by the choice of `n_clusters`.
To determine the optimal number of clusters, both the Elbow Method and Silhouette Analysis were applied, which together supported the selection of six clusters as a balanced point between compactness and separation.

2. **HDBSCAN**

To assess sensitivity to density parameters, `min_cluster_size` was varied from 5 to 50 while keeping `min_samples=5`.
The algorithm consistently identified three clusters for smaller values (5–15) with approximately 60 noise points and a silhouette around 0.25.
As `min_cluster_size` increased beyond 20, HDBSCAN merged clusters, producing only two groups and increasing noise to 76 points, with the silhouette dropping to 0.20.
These results indicate that the dataset lacks strongly defined high-density regions, leading HDBSCAN to treat many points as noise or merge nearby structures.

3. **Gaussian Mixture Model (GMM)**

The number of mixture components was a key factor influencing model behavior.
Using the Bayesian Information Criterion (BIC) for model selection, the optimal configuration was found at 5 components, which yielded a silhouette score of approximately 0.40.
Compared to K-Means, GMM produced softer cluster boundaries, reflecting probabilistic overlaps between clusters and providing a more flexible representation of underlying data structure.

| Algorithm | Silhouette Score | Notable Behavior |
|------------|-----------------|------------------|
| K-Means | 0.43 | Stable, clear segmentation |
| GMM | 0.40 | Soft overlaps, interpretable |
| HDBSCAN | 0.25 | High noise sensitivity |

# Discussion
From the experiments and observations presented in this report, it is clear that the performance of unsupervised algorithms depends heavily on the choice of hyperparameters and features.
While this is also true for supervised learning, the absence of target labels in unsupervised methods makes hyperparameter tuning even more critical, since the validity and interpretability of the clusters rely entirely on the structure inferred from data.

Among the three approaches tested, K-Means produced the most consistent and interpretable clusters, aligning with expectations from prior studies on this dataset.
Gaussian Mixture Models (GMM) also performed competitively, offering a probabilistic perspective that can capture overlapping boundaries between groups. However, the soft assignments from GMM may be less suitable in use cases requiring clear, discrete segmentation.

If these clustering outcomes were to inform business decisions, each method could support a different analytical goal:

* **K-Means** — general segmentation and decision making.

* **GMM** — anomaly or outlier detection (e.g., identifying low-likelihood or VIP customers).

* **HDBSCAN** — noise identification or discovery of rare, potentially important subgroups (e.g., high-value or fraudulent behavior).

# Conclusion
This study explored three representative clustering paradigms: **partition-based (K-Means), probabilistic (Gaussian Mixture Models),** and **density-based (HDBSCAN)** to analyze the Mall Customers dataset. The results highlighted how the effectiveness of unsupervised learning depends heavily on the choice of hyperparameters, feature scaling, and the underlying data distribution.

Among the evaluated models, K-Means achieved the most stable and interpretable structure (Silhouette ≈ 0.43), followed closely by GMM (Silhouette ≈ 0.40), which captured soft cluster boundaries and probabilistic overlaps. HDBSCAN, while powerful for non-spherical or noisy data, produced less distinct groups (Silhouette ≈ 0.25), reflecting the dataset’s limited density variation.

Overall, the experiments emphasize that unsupervised learning is as much an art as a science requiring iterative tuning, visualization, and judgment rather than fixed accuracy metrics. Future work could extend these findings by incorporating dimensionality reduction pipelines, feature selection, or testing on high-dimensional, real-world datasets to evaluate generalization.

### References
- [Mall Customers Dataset – Kaggle](https://www.kaggle.com/vjchoudhary7/customer-segmentation-tutorial-in-python)
- Pedregosa et al. (2011). *Scikit-learn: Machine Learning in Python*. JMLR.
- McInnes, L., Healy, J., & Astels, S. (2017). *hdbscan: Hierarchical density-based clustering*. JOSS.
