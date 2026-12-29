# Regional Socioeconomic Clustering in Indonesia
*An Academic Data Wrangling and Unsupervised Machine Learning Project | Data Science – Universitas Negeri Surabaya*

## Project Overview
This project analyzes and clusters Indonesian districts and cities based on nutritional, poverty, and socioeconomic indicators in 2024.

Three clustering algorithms — K-Means, Hierarchical Clustering, and DBSCAN — are implemented and compared to identify regional characteristics and similarities.

The resulting clusters are further examined in relation to the 2026 Free Nutritious Meals Program (MBG) records and the 2025–2029 disadvantaged regions (3T) classification.

## Project Objectives
- Integrate and preprocess multiple regional datasets.
- Explore nutritional and socioeconomic characteristics across Indonesian districts and cities.
- Identify regional groups using unsupervised machine learning.
- Compare the performance and interpretability of three clustering algorithms.
- Examine cluster characteristics in relation to MBG records and 3T classifications.

## Dataset
The project integrates eight datasets covering nutritional, socioeconomic, and external regional indicators.

### Main Clustering Indicators (2024)
| Indicator | Description |
|---|---|
| Stunting | Stunting prevalence |
| Poverty | Poverty percentage |
| Sanitation | Access to adequate sanitation |
| Drinking Water | Access to adequate drinking water |
| Education | Average years of schooling |
| Unemployment | Open unemployment rate |

### External Analysis
- Free Nutritious Meals Program (MBG) records — 2026.
- Disadvantaged regions (3T) classification — 2025–2029.

Only the six 2024 indicators are used as clustering features. The external datasets are analyzed after clustering to provide additional regional context.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook

## Methodology
### 1. Data Preparation
- Auditing eight raw datasets.
- Checking data availability and structure.
- Preparing project directories.

### 2. Data Wrangling & Preprocessing
- Standardizing regional names.
- Integrating multiple datasets.
- Validating poverty measurement units.
- Handling and documenting missing values.
- Preparing the final clustering dataset.

### 3. Exploratory Data Analysis (EDA)
- Descriptive statistics.
- Distribution analysis using histograms and KDE.
- Outlier detection using the IQR method.
- Correlation analysis using a Pearson heatmap.

### 4. Data Standardization
The six clustering indicators are standardized using StandardScaler to reduce the influence of differences in measurement scales.

### 5. Clustering Modeling
Three unsupervised machine learning algorithms are implemented and compared.

#### K-Means Clustering
- Evaluating cluster numbers from 4 to 10.
- Applying the Elbow Method.
- Selecting the final number of clusters using the Silhouette Score.

#### Hierarchical Clustering
- Comparing Ward, Complete, and Average linkage.
- Evaluating cluster numbers from 4 to 6.
- Visualizing the hierarchical structure using a dendrogram.

#### DBSCAN
- Exploring density-based clustering.
- Using the K-Distance Graph to estimate epsilon.
- Applying grid search to select clustering parameters.
- Identifying noise observations.

### 6. Model Evaluation
The clustering algorithms are evaluated using:

| Evaluation Metric | Preferred Direction |
|---|---|
| Silhouette Score | Higher |
| Davies-Bouldin Index | Lower |
| Calinski-Harabasz Index | Higher |

The comparison also considers regional coverage, noise observations, and cluster interpretability.

For DBSCAN, internal evaluation metrics are calculated using non-noise observations.

### 7. Cluster Profiling
The resulting clusters are interpreted based on the average characteristics of the six nutritional and socioeconomic indicators.

### 8. External Analysis
The cluster profiles are examined alongside:

- MBG implementation records in the available 2026 dataset.
- Distribution of disadvantaged regions (3T) for 2025–2029.
- Regional distribution of recorded MBG beneficiaries.

## Data Analysis Workflow
Data Collection → Data Wrangling → Exploratory Data Analysis → Standardization → Clustering → Model Evaluation → Cluster Profiling → External Analysis

## Visualizations
The project includes several analytical visualizations:

- Indicator distributions.
- Outlier boxplots.
- Correlation heatmap.
- K-Means Elbow and evaluation curves.
- Hierarchical clustering dendrogram.
- DBSCAN K-Distance Graph.
- Clustering comparison using PCA visualization.
- Socioeconomic cluster profiles.
- Distribution of MBG records and disadvantaged regions across clusters.

## Key Analytical Approach
The notebook compares the three clustering algorithms using internal evaluation metrics and interpretability considerations.

K-Means cluster assignments are used for the subsequent external analysis of MBG records and 3T classifications.

The analysis is designed to describe regional similarities and differences rather than establish causal relationships between socioeconomic conditions and government programs.

## Repository Structure

```text
indonesia-regional-clustering/
├── data/
│   ├── raw/
│   ├── processed/
│   └── final/
├── results/
│   ├── metrics/
│   ├── tables/
│   ├── cluster_assignments/
│   └── figures/
├── regional_clustering.ipynb
├── requirements.txt
└── README.md
```

## How to Run
Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Place the required CSV datasets inside the `data/raw/` directory, following the filenames specified in the notebook.

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially to reproduce the preprocessing, clustering, evaluation, and visualization workflow.

## Limitations
- Clustering results depend on the selected indicators and preprocessing choices.
- Cluster labels describe relative similarities and should not be interpreted as absolute regional rankings.
- DBSCAN evaluation excludes noise observations when calculating internal clustering metrics.
- The MBG analysis reflects records available in the dataset, not total program coverage or effectiveness.
- The clustering indicators and external datasets refer to different periods.
- The analysis does not establish causal relationships between regional conditions and external programs.

## Academic Context
Developed as part of a Data Wrangling course in the undergraduate Data Science program at Universitas Negeri Surabaya (UNESA).

**Author:** Nabila Rava Ailshavana
