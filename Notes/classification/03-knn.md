# KNN Classification

## Algorithm
1. Scale the features.
2. Choose $K$.
3. Compute distances from the query to all training points.
4. Take the $K$ nearest.
5. Return the majority class.

$$\hat y=\arg\max_c\sum_{i\in N_K(x)}I(y_i=c)$$

- $N_K(x)$: the $K$ nearest neighbours
- $c$: a class
- $I$: 1 if true, otherwise 0

## Worked example
Query $(3,3)$

| Point | Class | Euclidean distance |
|---|---|---|
| (2,3) | A | 1.00 |
| (4,4) | B | 1.41 |
| (3,5) | B | 2.00 |
| (1,2) | A | 2.24 |
| (5,5) | B | 2.83 |

$K=1$ gives A. $K=3$ gives B.

Weighted $K=3$ ($w=1/d$): A $=1$, B $=1.21$, so B.

## Choosing K
Small $K$: low bias, high variance. Large $K$: high bias, low variance. Choose by cross-validation. An odd $K$ avoids ties in binary problems.

Distance metrics, scaling and limitations are in [the regression note](../regression/07-knn-kernel-distances-scaling.md).

## KNN vs K-Means

| | KNN | K-Means |
|---|---|---|
| Learning | Supervised | Unsupervised |
| Purpose | Classification, regression | Clustering |
| $K$ means | Neighbours | Clusters |
| Training | Stores data | Iteratively moves centroids |

K-Means: assign points to the nearest centroid, recompute each centroid as the mean, repeat.

Example: points $1,2,8,9$ with starting centroids $1,2$ converge to clusters $\{1,2\}$ and $\{8,9\}$, centroids $1.5$ and $8.5$.