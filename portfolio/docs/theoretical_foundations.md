# Theoretical Foundations

## K-Means
Minimizes within-cluster sum of squared distances to centroids. Assumes roughly spherical/equal-variance clusters and requires k.

## Silhouette score
For each point, s=(b-a)/max(a,b), where a is mean intra-cluster distance and b is nearest-cluster distance. Values near 1 indicate good separation; near 0 overlap.

## PCA
Linear projection maximizing variance; used here only for visualization.
