# ML Clustering Exercise

This repository contains a clustering exercise performed on the classic Iris dataset using Python, scikit-learn, and visualization tools.

## Exercise Objective

- Explore unsupervised clustering methodologies.
- Compare density-based clustering (DBSCAN) with partition-based clustering (K-Means).
- Use the Elbow Method and Silhouette Score to select the optimal number of clusters.
- Visualize the final clustering result on a 2D projection of the Iris data.

## Notebook

- `ML_Clustering_Exercise.ipynb`: Jupyter Notebook with the complete analysis workflow.

## Key Steps

1. Load the Iris dataset and explore the feature measurements.
2. Standardize the data using `StandardScaler`.
3. Run DBSCAN for several `eps` values and summarize cluster/noise results.
4. Apply K-Means for `K = 1..10` and compute inertia and silhouette scores.
5. Detect the elbow point to select the best number of clusters.
6. Run final K-Means with the selected `K` and evaluate cluster quality.
7. Visualize the clustering result using 2D projections.

## Final Results

- Selected clustering method: **K-Means**
- Selected number of clusters: **Based on Elbow Method**
- Final evaluation metrics include **inertia** and **silhouette score**.

## Images

### Elbow Method

![Elbow Method](img/elbow.png)

### Silhouette Score

![Silhouette Score](img/silhouette.png)

### Final Clustering Visualization

![Final Clustering Result](img/clustering.png)

## How to Run

1. Open `ML_Clustering_Exercise.ipynb` in Jupyter Notebook or JupyterLab.
2. Run the notebook cells in order.
3. Review the output for DBSCAN summary, inertia table, silhouette scores, and final cluster plots.

## Notes

- The notebook ignores the Iris class labels while performing clustering.
- The final cluster evaluation is based on internal metrics, not the known species labels.
- The included images show the main analysis and final clustering outcomes.
