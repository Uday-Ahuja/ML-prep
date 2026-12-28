# Regularized Regression

Regularization adds a penalty on coefficient size to reduce variance. The intercept $\theta_0$ is not penalized. Standardize features first.

- $\lambda \ge 0$: penalty strength
- $\lambda = 0$: plain OLS
- Large $\lambda$: smaller coefficients, more bias, less variance

## Ridge (L2)
$$J(\theta)=\sum_{i=1}^{m}(y_i-\hat y_i)^2+\lambda\sum_{j=1}^{n}\theta_j^2$$

Closed form:
$$\theta=(X^TX+\lambda I)^{-1}X^Ty$$

$I$ is the identity matrix, with 0 in the intercept position. Ridge shrinks coefficients but does not make them exactly zero. Use it with correlated features.

Example (one centred feature): $\sum x_iy_i = 3$, $\sum x_i^2 = 2$

$$\theta=\frac{3}{2+\lambda}$$

$\lambda=0$ gives $1.5$. $\lambda=1$ gives $1.0$.

## Lasso (L1)
$$J(\theta)=\frac12\sum_{i=1}^{m}(y_i-\hat y_i)^2+\lambda\sum_{j=1}^{n}|\theta_j|$$

Lasso can set coefficients exactly to zero, so it selects features. $|\theta|$ is not differentiable at 0, so plain gradient descent is replaced by coordinate descent.

## Coordinate descent
Update one coefficient at a time, holding the others fixed, and cycle until convergence.

$$\theta_j=\frac{S(\rho_j,\lambda)}{z_j}, \quad \rho_j=\sum_i x_{ij}\left(y_i-\hat y_i^{(-j)}\right), \quad z_j=\sum_i x_{ij}^2$$

- $\hat y_i^{(-j)}$: prediction without feature $j$
- $S$: soft-thresholding

$$S(\rho,\lambda)=\begin{cases}\rho-\lambda & \rho>\lambda\\0 & |\rho|\le\lambda\\\rho+\lambda & \rho<-\lambda\end{cases}$$

Same data: $\rho=3$, $z=2$. $\lambda=1$ gives $\theta=1$. $\lambda=3$ gives $\theta=0$.

## Elastic Net (hybrid of L1 and L2)
$$J(\theta)=\frac12\sum(y_i-\hat y_i)^2+\lambda_1\sum|\theta_j|+\lambda_2\sum\theta_j^2$$

$\lambda_1$ controls sparsity and $\lambda_2$ controls shrinkage. Use it when correlated features come in groups.

## Comparison

| | Ridge | Lasso | Elastic Net |
|---|---|---|---|
| Penalty | $\theta^2$ | $\lvert\theta\rvert$ | Both |
| Zero coefficients | No | Yes | Yes |
| Closed form | Yes | No (in general) | No (in general) |
| Correlated features | Shares weight | Tends to pick one | Keeps groups |

The scale of $\lambda$ depends on how the loss is written ($\frac12$, $\frac1{2m}$ or neither). Check the question's formula.