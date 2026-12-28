# Cereal Product Segmentation for Nutritional Strategy

An unsupervised machine learning project that segments 74 commercial breakfast cereals by their nutritional composition (per 100g serving) using **K-Means**, **Hierarchical Agglomerative Clustering**, and **DBSCAN**.

---

## Project Objectives

- Explore and clean commercial cereal nutritional data (`Calories`, `Protein (g)`, `Fat`, `Sugars`, `Vitamins and Minerals`).
- Standardize features using `StandardScaler` ($\mu = 0, \sigma = 1$) to prevent scale distortion in Euclidean distance calculations.
- Apply and compare three clustering paradigms:
  1. **K-Means Clustering** (Partitional)
  2. **Agglomerative Hierarchical Clustering** (Ward's linkage + Dendrogram)
  3. **DBSCAN** (Density-based clustering + outlier detection)
- Project the 5D feature space onto 2D using **PCA** for visual boundary comparison.
- Profile each segment and identify underserved nutritional market gaps for product strategy.

---

## Repository Structure

```text
.
├── dataset/
│   └── original_dataset.csv
├── cereal_product_segmentation.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Dataset Description

The dataset (`dataset/original_dataset.csv`) contains **74 cereal products** across **7 manufacturers** with 7 attributes:

| Column | Type | Description |
| :--- | :--- | :--- |
| `Cereal Name` | Categorical | Product name |
| `Manufacturer` | Categorical | Cereal brand/manufacturer (e.g., Kelloggs, General Mills, Post) |
| `Calories` | Numeric | Energy value in kcal per 100g serving |
| `Protein (g)` | Numeric | Protein content in grams per 100g serving |
| `Fat` | Numeric | Total fat content in grams per 100g serving |
| `Sugars` | Numeric | Sugar content in grams per 100g serving |
| `Vitamins and Minerals` | Numeric | Micronutrient fortification level (0, 25, or 100) |

**Data Cleaning Note**: `Quaker_Oatmeal` contained an invalid negative sugar value (`-1`), which was treated as missing and imputed with the dataset median (`6.0g`).

---

## Methodology

1. **Exploratory Data Analysis (EDA)**: Inspected distributions, boxplots, manufacturer counts, and feature correlations.
2. **Preprocessing**: Separated metadata (`Cereal Name`, `Manufacturer`) from the 5 numerical features and applied `StandardScaler`.
3. **K-Means Clustering**: Evaluated $k \in [2, 10]$ via Elbow Method (WCSS) and Silhouette Score; selected $k = 4$.
4. **Hierarchical Clustering**: Built a Ward's linkage dendrogram and extracted 4 clusters; measured alignment with K-Means using Adjusted Rand Index (ARI).
5. **DBSCAN**: Used a 4-NN distance plot to select $\epsilon = 1.4$ and `min_samples = 4`, separating dense cores from atypical niche products (`-1`).
6. **PCA Visualization & Profiling**: Reduced 5D features to 2 Principal Components and profiled cluster centroids by manufacturer.

---

## Installation & Usage

1. Clone the repository and navigate to the project directory:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook and open `cereal_product_segmentation.ipynb`:
   ```bash
   jupyter notebook cereal_product_segmentation.ipynb
   ```

---

## Key Results

- **PCA**: The first 2 Principal Components capture **62.66%** of total nutritional variance (PC1: 38.70%, PC2: 23.96%).
- **K-Means ($k = 4$, Silhouette = 0.3273)** identified four distinct market segments:
  - **Cluster 0 (14 cereals)** — *Hearty / Higher-Fat & Protein* (avg 118.6 kcal, higher fat & protein)
  - **Cluster 1 (31 cereals)** — *Light / Low-Calorie & Low-Sugar* (avg 92.9 kcal, 3.2g sugar)
  - **Cluster 2 (23 cereals)** — *Sweetened / High-Sugar* (avg 111.7 kcal, 11.7g sugar)
  - **Cluster 3 (6 cereals)** — *100%-Fortified / High-Vitamin* (avg 116.7 kcal, 100% vitamins & minerals; exclusively Kelloggs and General Mills)
- **Hierarchical Clustering (Ward, $k = 4$, Silhouette = 0.3051)** produced closely aligned segments.
- **DBSCAN ($\epsilon = 1.4$, `min_samples = 4`, non-noise Silhouette = 0.4490)** identified **2 dense cores** (58 standard-fortified and 4 100%-fortified cereals) and isolated **12 niche/outlier cereals** (`Puffed_Rice`, `All-Bran_with_Extra_Fiber`, `Cheerios`, `Special_K`, `100%_Natural_Bran`, `Mueslix_Crispy_Blend`, etc.).

---

## Conclusion & Business Takeaways

- **Market Gap**: No cereal currently combines **high protein ($\ge 6\text{g}$)**, **low sugar ($< 4\text{g}$)**, and **100% vitamin fortification**, representing a clear opportunity for a fitness-oriented functional SKU.
- **Competitive Opportunity**: Smaller manufacturers (Post, Quaker Oats, Nabisco, Ralston Purina) currently have zero presence in the 100%-fortified segment.
- **Sugar Reformulation**: High-sugar cereals (Cluster 2) can be gradually reformulated to a moderate-sugar tier to reduce health-brand risk.
