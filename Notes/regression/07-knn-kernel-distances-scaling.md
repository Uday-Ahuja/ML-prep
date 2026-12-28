# KNN and Kernel Regression

Both are supervised, non-parametric and instance-based. They store the training data and do the work at prediction time (lazy learning).

## KNN regression
1. Choose $K$.
2. Compute the distance from the query to every training point.
3. Pick the $K$ nearest.
4. Average their targets.

$$\hat y=\frac1K\sum_{i\in N_K(x)}y_i$$

Distance-weighted form:
$$\hat y=\frac{\sum w_iy_i}{\sum w_i}, \qquad w_i=\frac1{d_i}$$

- $N_K(x)$: the $K$ nearest neighbours of $x$
- $d_i$: distance to neighbour $i$ (if $d_i=0$, return that $y_i$)

Example: $x=(1,2,3,6)$, $y=(2,4,5,9)$, query $2.5$, $K=3$

Distances: $1.5, 0.5, 0.5, 3.5$. Neighbour targets: $4,5,2$.

Plain: $\hat y=11/3=3.67$. Weighted: $\hat y=4.14$.

| $K$ | Fit | Bias | Variance |
|---|---|---|---|
| Small | Jagged, follows noise | Low | High |
| Large | Smooth, may underfit | High | Low |

## Kernel regression (Nadaraya-Watson)
$$\hat f(x)=\frac{\sum_{i=1}^{m}K\left(\frac{x-x_i}{h}\right)y_i}{\sum_{i=1}^{m}K\left(\frac{x-x_i}{h}\right)}$$

- $x$: query
- $x_i,y_i$: training sample
- $K$: kernel (weighting function)
- $h$: bandwidth

| Kernel | $K(u)$ | Support |
|---|---|---|
| Gaussian | $\frac1{\sqrt{2\pi}}e^{-u^2/2}$ | All points |
| Epanechnikov | $\frac34(1-u^2)$ | $\lvert u\rvert\le1$ |
| Uniform | $\frac12$ | $\lvert u\rvert\le1$ |
| Triangular | $1-\lvert u\rvert$ | $\lvert u\rvert\le1$ |

Example: same data, Gaussian, $h=1$, query $2.5$

Unnormalized weights $e^{-u^2/2}$: $0.325, 0.883, 0.883, 0.002$

$\hat f = 8.61/2.09 = 4.12$

The constant $\frac1{\sqrt{2\pi}}$ cancels in the ratio.

Small $h$ gives high variance. Large $h$ oversmooths. Choose $h$ by cross-validation. Estimates near the boundaries are biased; local linear regression reduces this.

## KNN vs Kernel regression

| | KNN | Kernel |
|---|---|---|
| Neighbourhood | Fixed count $K$ | Set by bandwidth $h$ |
| Weights | Equal or by distance | Given by kernel |
| Curve | Step-like | Smooth with a smooth kernel |
| Sparse regions | Neighbourhood widens | Few or no points get weight |

## Distance metrics

| Metric | Formula | Use |
|---|---|---|
| Euclidean | $\sqrt{\sum(a_i-b_i)^2}$ | Continuous data |
| Manhattan | $\sum\lvert a_i-b_i\rvert$ | Less outlier-sensitive |
| Minkowski | $(\sum\lvert a_i-b_i\rvert^p)^{1/p}$ | $p=1$ Manhattan, $p=2$ Euclidean |
| Chebyshev | $\max\lvert a_i-b_i\rvert$ | Largest single gap |
| Hamming | Count of differing positions | Categorical, binary |
| Cosine | $1-\frac{a\cdot b}{\lVert a\rVert\,\lVert b\rVert}$ | Text, direction matters |

Example: $(1,2)$ and $(4,6)$: Euclidean $5$, Manhattan $7$, Chebyshev $4$.

## Feature scaling
Large-range features dominate distances. For $(25, 50000)$ and $(45, 50500)$, the distance is about $500.4$, so age barely counts.

Min-max: $x'=\frac{x-x_{min}}{x_{max}-x_{min}}$. Example: $30$ in $[20,60]$ gives $0.25$.

Standardization: $z=\frac{x-\mu}{\sigma}$. Example: $x=70,\mu=50,\sigma=10$ gives $2$.

## Limitations
- Slow prediction and high memory use
- Curse of dimensionality: points become sparse and distances lose contrast
- Sensitive to irrelevant features and scaling
- Poor extrapolation