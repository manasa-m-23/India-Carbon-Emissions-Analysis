# Carbon Emissions & Economic Growth in India (1950–2022)

[![Research Platform](https://img.shields.io/badge/Platform-The%20LokLens-8c3839)](https://theloklens.github.io/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](notebooks/India_Carbon_Emissions_Capstone.ipynb)
[![Dataset](https://img.shields.io/badge/Data-Our%20World%20in%20Data-2b4743)](data/owid-co2-data.csv)
[![ML](https://img.shields.io/badge/Methods-PCA%20%2B%20K--Means-8c3839)](#methodology)

An undergraduate data science capstone project analyzing **73 years of India's carbon emissions (1950–2022)** using **Principal Component Analysis (PCA)** and **K-Means clustering** on historical Our World in Data indicators to examine how India's carbon footprint evolved alongside population growth and GDP expansion.

> **Quick Links:** [Open the Analysis Notebook](notebooks/India_Carbon_Emissions_Capstone.ipynb) · [Explore the Dataset](data/owid-co2-data.csv) · [View Extracted Charts](images/)

---

## Project Overview

This study applies unsupervised machine learning to historical environmental and macroeconomic data for India to identify structural eras in national CO₂ emissions and examine how economic development, population growth, and industrial activity co-move with carbon output.

### Objectives
- Clean and preprocess multi-decade environmental and economic indicators for India (`1950–2022`) from the global **Our World in Data (OWID)** CO₂ dataset.
- Reduce feature dimensionality with **Principal Component Analysis (PCA)** while retaining **≥ 95% of variance**.
- Identify distinct historical emissions regimes using **K-Means clustering** (validated via the **Elbow Method** across `k = 1..10`, comparing `k = 3` and `k = 4`).
- Visualize emissions trajectories, cluster profiles, and relationships between **GDP**, **population**, and **total CO₂ emissions**.

---

## Dataset

- **Source:** [Our World in Data — CO₂ and Greenhouse Gas Emissions Dataset](https://github.com/owid/co2-data) ([`data/owid-co2-data.csv`](data/owid-co2-data.csv))
- **Full Dataset:** `48,058` rows × `79` columns spanning global historical emissions and economic indicators.
- **Filtered Scope (India, 1950–2022):** `73` annual observations; dropping features with `> 50%` missing values retained **`61` columns** (`59` numeric indicators including `population`, `gdp`, `co2`, `coal_co2`, `oil_co2`, `gas_co2`, `cement_co2`, `energy_per_capita`, `land_use_change_co2`, and temperature-change shares).

---

## Methodology

1. **Preprocessing:**
   - Filtered `country == "India"` and `year >= 1950` (`73` years).
   - Dropped sparse indicators with `> 50%` missingness (`79 → 61` columns).
   - Applied **median imputation** (`SimpleImputer`) and **Z-score standardization** (`StandardScaler`).
2. **Dimensionality Reduction (PCA):**
   - `PCA(n_components=0.95)` compressed `59` standardized numeric indicators into **`6` principal components** capturing **`96.2%`** of total variance:
     - **PC1:** `69.8%` · **PC2:** `13.7%` · **PC3:** `4.4%` · **PC4:** `3.4%` · **PC5:** `2.8%` · **PC6:** `2.0%`
3. **Unsupervised Clustering (K-Means):**
   - Evaluated Sum of Squared Errors (SSE) for `k = 1..10` (`random_state=42`, `n_init=10`); the elbow curve points to **`k = 3`** as the primary parsimonious partition (with `k = 4` also profiled for finer temporal resolution).

---

## Key Findings

### Three Historical Emission Regimes (`k = 3`)

| Cluster | Historical Era (Mean Year) | Years (`n`) | Avg. Population | Avg. GDP (USD) | Avg. Cement CO₂ (Mt) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **0** | Early Industrialization (`1965.0`) | 31 | ~509M | USD 635.8B | 5.06 |
| **1** | Economic Transition (`1993.5`) | 26 | ~938M | USD 2.17T | 31.31 |
| **2** | Rapid Modern Growth (`2014.5`) | 16 | ~1.31B | USD 6.34T | 112.80 |

- **Strong Coupling of Growth & Emissions:** Total CO₂ emissions accelerate sharply across clusters as GDP expands nearly **10×** and population grows **2.6×** between Cluster 0 and Cluster 2.
- **Four-Cluster Refinement (`k = 4`):** Further splits the post-independence trajectory into four distinct periods (mean years `1956.0`, `1974.5`, `1997.0`, and `2015.0`), illustrating the steepening emissions curve after economic liberalization in the 1990s and post-2007 industrial expansion.

### Methodological Notes & Limitations
- **Temporal Clustering Caveat:** Because `year` and cumulative emissions variables are included among the 59 PCA inputs, K-Means naturally partitions observations into contiguous chronological eras—making the clusters best interpreted as **historical emission-development regimes** rather than time-independent structural types.
- **Future Work:** Detrended / first-differenced indicators, time-series forecasting (ARIMA / Prophet), supervised feature-importance attribution (e.g., Random Forest / SHAP on sector-level emissions), and cross-country comparative clustering.

---

## Visualizations

| Optimal Clusters — Elbow Method | K-Means Clustering on PCA (`k = 3`) |
| :---: | :---: |
| ![Elbow Method](images/01_elbow_method.png) | ![K-Means 3 Clusters](images/02_kmeans_3_clusters.png) |

| India Total CO₂ Emissions Trend (1950–2022) | GDP, Population & CO₂ by Cluster (`k = 3`) |
| :---: | :---: |
| ![CO2 Trends in India](images/04_co2_trends_india.png) | ![Pairplot 3 Clusters](images/06_pairplot_3_clusters.png) |

| K-Means Clustering on PCA (`k = 4`) | CO₂ Distribution Across Clusters (`k = 3`) |
| :---: | :---: |
| ![K-Means 4 Clusters](images/03_kmeans_4_clusters.png) | ![CO2 Histograms](images/08_co2_hist_3_clusters.png) |

---

## Repository Structure

```text
India-Carbon-Emissions-Analysis/
├── data/
│   └── owid-co2-data.csv                        # Our World in Data CO2 dataset
├── images/
│   ├── 01_elbow_method.png                      # SSE vs. number of clusters
│   ├── 02_kmeans_3_clusters.png                 # PCA K-Means (k=3)
│   ├── 03_kmeans_4_clusters.png                 # PCA K-Means (k=4)
│   ├── 04_co2_trends_india.png                  # India total CO2 emissions over time
│   ├── 05_correlation_heatmap.png               # Full correlation heatmap
│   ├── 06_pairplot_3_clusters.png               # GDP, population & CO2 pairplot (k=3)
│   ├── 07_pairplot_4_clusters.png               # GDP, population & CO2 pairplot (k=4)
│   ├── 08_co2_hist_3_clusters.png               # CO2 histograms by cluster (k=3)
│   └── 09_co2_hist_4_clusters.png               # CO2 histograms by cluster (k=4)
├── notebooks/
│   └── India_Carbon_Emissions_Capstone.ipynb    # Full Python capstone analysis notebook
├── requirements.txt                             # Python dependencies
└── README.md                                    # Project documentation
```

---

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/manasa-m-23/India-Carbon-Emissions-Analysis.git
   cd India-Carbon-Emissions-Analysis
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch [`notebooks/India_Carbon_Emissions_Capstone.ipynb`](notebooks/India_Carbon_Emissions_Capstone.ipynb) in Jupyter Notebook or Google Colab.

---

## Author & Attribution

**Manasa M.** · Undergraduate Data Science Capstone Project · Featured on [**The LokLens**](https://theloklens.github.io/)

Dataset credit: **Our World in Data** (*CO₂ and Greenhouse Gas Emissions*, CC BY 4.0).
