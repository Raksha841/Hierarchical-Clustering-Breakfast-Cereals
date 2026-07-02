
#  Hierarchical Clustering: Breakfast Cereals Segmentation

A data science case study that uses **hierarchical (agglomerative) clustering** to segment breakfast cereals based on their nutritional profiles — with a real-world application to designing healthier school cafeteria menus.

---

##  Project Overview

This project analyzes a dataset of 77 breakfast cereals and their nutritional attributes (calories, protein, fat, sodium, fiber, carbohydrates, sugar, potassium, vitamins, and consumer rating) to identify natural groupings among cereals. The goal is to answer a practical business question: **how can an elementary school select a variety of cereals that all support a healthy diet?**

Using hierarchical clustering, cereals are grouped into segments with similar nutritional characteristics, which are then interpreted and translated into an actionable recommendation.

---

##  Business Problem

Elementary public schools want to rotate a different cereal each day in their cafeterias, but every option offered must support a healthy diet. This project identifies clusters of "healthy cereals" so the school can offer variety without compromising nutrition.

---

##  Dataset

- **Source:** Cereals dataset (77 cereals × 16 attributes)
- **Key features:** calories, protein, fat, sodium, fiber, carbohydrates, sugars, potassium, vitamins, shelf, weight, cups, rating
- **Preprocessing:**
  - Dropped rows with missing values (carbo, sugars, potass) → 74 rows retained
  - Removed categorical columns (`name`, `mfr`, `type`) prior to clustering
  - Verified no duplicate records

---

##  Methodology

1. **Exploratory Data Analysis (EDA)**
   - Distribution and skewness checks for all numerical variables
   - Correlation heatmap to understand relationships between nutrients and rating
2. **Data Preparation**
   - Standardized all numerical features using `StandardScaler` (z-score scaling)
3. **Hierarchical Clustering**
   - Built dendrograms using multiple linkage methods: single, complete, average, centroid, weighted, and Ward (Euclidean distance)
   - Evaluated linkage methods using **cophenetic correlation** to identify the best-fitting combination
   - Selected **Euclidean distance with single linkage**, which produced the highest cophenetic correlation
4. **Cluster Selection & Profiling**
   - Visual inspection of the dendrogram suggested **4 clusters**
   - Fit `AgglomerativeClustering` with 4 clusters and profiled each segment by average nutritional values and cluster size

---

##  Key Findings

- **4 distinct cereal segments** were identified based on nutritional composition.
- **Cluster 2 ("Healthy Star" group)** — e.g., All-Bran, All-Bran with Extra Fiber: very high fiber and protein, low sugar/fat, and the highest consumer ratings.
- **Cluster 1 ("Super Clean" group)** — e.g., Puffed Rice, Puffed Wheat: zero fat, zero sodium, zero sugar — an excellent low-additive option.
- Clusters 0 and 3 generally showed higher average sugar and fat content, making them less suitable for a daily healthy rotation.

###  Recommendation
The school should draw its cereal rotation from **Cluster 1 and Cluster 2**, offering 5 distinct healthy options (3 from Cluster 2, 2 from Cluster 1). This balances high-fiber/high-protein cereals with zero-additive options, giving kids variety while keeping every choice nutritionally sound.

---

##  Tools & Libraries

- **Python:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **Clustering:** scikit-learn (`StandardScaler`, `AgglomerativeClustering`), scipy (`linkage`, `dendrogram`, `cophenet`, `pdist`)
- **Environment:** Google Colab / Jupyter Notebook

---

##  Repository Structure

```
├── Hierarchical_clustering_Breakfast_cereals.ipynb   # Main analysis notebook
├── README.md                                         # Project documentation
└── data/
    └── Cereals.csv                                   # Dataset (add if sharing publicly)
```

---

##  How to Run

1. Clone this repository or download the notebook.
2. Install the required libraries:
   ```
   pip install numpy pandas matplotlib seaborn scikit-learn scipy yellowbrick
   ```
3. Open `Hierarchical_clustering_Breakfast_cereals.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
4. Update the dataset file path if needed, then run all cells.

---

##  Author

**Raksha Chabhadia**
MBA-Business Analytics
