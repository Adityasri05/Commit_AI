# DBSCAN: Density-Based Clustering

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) groups observations that form dense regions. Unlike K-means, it does not require the number of clusters in advance and can discover non-spherical cluster shapes. It can also label isolated observations as noise.

## The two parameters

- **eps:** the neighborhood radius. Two points are neighbors when their distance is at most eps.
- **min_samples:** the minimum number of observations in an eps-neighborhood for a point to count as a core point. Scikit-learn includes the point itself in this count.

DBSCAN classifies points as:

- **Core:** has at least min_samples points in its eps-neighborhood.
- **Border:** is not core, but lies within the neighborhood of a core point.
- **Noise:** is not density-reachable from any core point.

Clusters grow from core points through density-connected neighborhoods. Border points can be reachable from more than one cluster; their assignment can depend on traversal order.

## When DBSCAN is useful

- Discovering geographic hotspots or spatial groupings.
- Finding irregularly shaped clusters.
- Identifying outliers without forcing every point into a cluster.
- Exploring data when the number of groups is unknown.

It is less suitable when clusters have very different densities, distances are not meaningful, or the feature space is extremely high-dimensional.

## Practical scikit-learn example

~~~python
import numpy as np
from sklearn.cluster import DBSCAN
from sklearn.preprocessing import StandardScaler

# X contains numeric features. Fit scaling only on the data being clustered.
X_scaled = StandardScaler().fit_transform(X)

model = DBSCAN(eps=0.35, min_samples=6, metric="euclidean")
labels = model.fit_predict(X_scaled)

cluster_ids = set(labels) - {-1}
noise_count = int(np.sum(labels == -1))

print("Clusters:", len(cluster_ids))
print("Noise observations:", noise_count)
~~~

The values of eps and min_samples above are illustrative, not universal defaults. Scale features before using a distance-based method, and select the metric based on the meaning of the data.

## Choosing eps and min_samples

1. Standardize or otherwise normalize features when units differ.
2. Choose a distance metric appropriate to the feature representation.
3. Inspect a sorted k-distance plot, where k is often related to min_samples. A bend can suggest a candidate eps, but it is only a heuristic.
4. Compare cluster stability and sizes across nearby parameter values.
5. Inspect noise points and representative members with domain knowledge.

Do not select parameters only because they produce a desired number of clusters. If density varies substantially, consider HDBSCAN or OPTICS rather than forcing one global eps.

## Evaluation

If trusted labels are available for evaluation, compare assignments with an external metric such as adjusted Rand index. Without labels, inspect cluster stability, sizes, domain usefulness, and internal metrics such as silhouette with care.

Silhouette can be misleading for non-convex clusters and when noise points are included as if they formed one ordinary cluster. Report how noise was handled.

## Common pitfalls

- Running DBSCAN on unscaled features so one large-unit feature dominates distance.
- Assuming eps has the same meaning in every dataset.
- Treating every noise point as a bad data record; it may be a valuable rare case.
- Using Euclidean distance on sparse, high-dimensional embeddings without checking whether it is appropriate.
- Expecting one eps to separate clusters with very different densities.
- Ignoring worst-case memory use: neighborhood queries can become expensive when eps is large or the data is dense.

## Practice

Generate two interlocking non-circular clusters plus scattered noise. Compare K-means and DBSCAN. Plot the assignments, count noise points, and vary eps to see when clusters merge or fragment.

## References

- [Scikit-learn: DBSCAN](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html)
- [Ester et al., A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise](https://www.aaai.org/Papers/KDD/1996/KDD96-037.pdf)

**Key takeaway:** DBSCAN discovers density-connected groups and leaves unsupported points as noise. Its success depends heavily on feature scaling, distance choice, and whether a single density threshold is reasonable.