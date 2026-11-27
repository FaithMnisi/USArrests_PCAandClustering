# US Arrests: PCA and Clustering

Unsupervised learning on state-level crime data for the 50 US states. The project uses Principal Component Analysis (PCA) to find the main patterns in the data, then groups the states with K-means and hierarchical clustering and checks whether the two methods agree.

Completed as part of the HyperionDev Data Science bootcamp.

## Key results

- **PCA:** The first two principal components explain **86.8%** of the variance (PC1 62.0%, PC2 24.7%). PC1 loads about equally on murder, assault and rape, so it works as an overall crime-level axis. PC2 is driven mainly by urban population.
- **Choosing k:** The elbow curve is ambiguous between 2 and 4 clusters. The silhouette score is highest at **k = 2** (about 0.41), so two clusters were used.
- **K-means (k = 2):** The states split into a lower-crime group (30 states) and a higher-crime group (20 states). The groups differ mainly in crime rates, and only slightly in urban population.
- **Hierarchical clustering:** Average linkage had the highest silhouette score (0.408), with complete linkage almost identical (0.405) and single linkage much lower (0.235).
- **Agreement between methods:** Average-linkage clusters match the K-means clusters exactly (adjusted Rand index = **1.0**), so both methods find the same two groups.

| Cluster | States | Murder | Assault | UrbanPop | Rape |
|---|---|---|---|---|---|
| Lower crime | 30 | 4.87 | 114.43 | 63.63 | 15.94 |
| Higher crime | 20 | 12.17 | 255.25 | 68.40 | 29.16 |

*Values are cluster means of the original variables.*

## Dataset

`UsArrests.csv` has one row per state and four numeric variables:

| Variable | Description |
|---|---|
| Murder | Murder arrests per 100,000 residents |
| Assault | Assault arrests per 100,000 residents |
| Rape | Rape arrests per 100,000 residents |
| UrbanPop | Percentage of the population living in urban areas |

There are no missing values.

## Method

1. **Exploration:** summary statistics, histograms and a correlation heatmap. Murder and assault are strongly correlated (0.80).
2. **Standardisation:** all features scaled with `StandardScaler`, so that Assault (range 45 to 337) does not dominate the distance calculations.
3. **PCA:** explained variance (scree plot), component loadings, a biplot and feature importance on PC1 and PC2.
4. **K-means:** the elbow method and silhouette scores to choose k, then a final model with k = 2, plotted on the first two principal components, with a table of cluster means.
5. **Hierarchical clustering:** dendrograms for single, complete and average linkage, a silhouette comparison of the three, and a direct comparison with the K-means clusters.

## Tools

Python, Pandas, NumPy, Scikit-learn, SciPy, Matplotlib, Seaborn, Jupyter Notebook

## Run it yourself

```bash
pip install pandas numpy scikit-learn scipy matplotlib seaborn jupyter
jupyter notebook USArrests_PCA.ipynb
```

Place `UsArrests.csv` in the same folder as the notebook.

## Limitations

- The dataset has only 50 observations and four variables, so the results are descriptive and should not be generalised.
- The clusters describe patterns in this data. They do not explain why crime rates differ between states, and the results show association, not causation.
- The data is a historical snapshot and does not reflect current crime rates.
