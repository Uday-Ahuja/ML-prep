# Linear Regression

## Hypothesis
Simple:
$$h_\theta(x) = \theta_0 + \theta_1 x$$

Multiple:
$$h_\theta(x) = \theta_0 + \theta_1 x_1 + \dots + \theta_n x_n = \theta^T x$$

- $\theta_0$: intercept, the prediction when all inputs are 0
- $\theta_j$: change in prediction per unit rise in $x_j$, other inputs fixed
- $n$: number of features ($x_0 = 1$ in the vector form)

## Cost function
$$J(\theta) = \frac{1}{2m}\sum_{i=1}^{m}\left(h_\theta(x^{(i)}) - y^{(i)}\right)^2$$

- $m$: number of training samples
- $x^{(i)}, y^{(i)}$: the $i$-th sample

It measures average squared error. Squaring stops signs cancelling and penalises large errors more. The $\frac12$ cancels on differentiation.

## Ordinary Least Squares (OLS)
OLS picks the parameters that minimise the sum of squared residuals $\sum (y_i - \hat y_i)^2$.

For one feature:
$$\theta_1 = \frac{\sum (x_i-\bar x)(y_i-\bar y)}{\sum (x_i-\bar x)^2}, \qquad \theta_0 = \bar y - \theta_1 \bar x$$

- $\bar x, \bar y$: means

## Worked example
Data: $x = (1,2,3)$, $y = (2,4,5)$

$\bar x = 2$, $\bar y = 11/3$

$\theta_1 = 3/2 = 1.5$

$\theta_0 = 11/3 - 3 = 0.667$

Model: $\hat y = 0.667 + 1.5x$

Predictions: $2.167, 3.667, 5.167$

$J = 0.1667/6 = 0.0278$

## Matrix form and Normal Equation
$$\hat y = X\theta, \qquad J(\theta) = \frac{1}{2m}(X\theta-y)^T(X\theta-y)$$

Setting $\nabla J = 0$:
$$\theta = (X^TX)^{-1}X^Ty$$

- $X$: $m \times (n+1)$ matrix, first column all ones
- $y$: $m \times 1$ target vector

Use it when $n$ is small. No learning rate or iterations, but solving costs about $O(n^3)$.

Same data:
$$X^TX=\begin{bmatrix}3&6\\6&14\end{bmatrix},\quad X^Ty=\begin{bmatrix}11\\25\end{bmatrix},\quad \theta=\begin{bmatrix}0.667\\1.5\end{bmatrix}$$

$X^TX$ is not invertible when features are linearly dependent or $n+1 > m$. Fix by removing features, using the pseudo-inverse, or using Ridge.

## Assumptions
- Linear relationship in the parameters
- Independent errors
- Constant error variance (homoscedasticity)
- Normally distributed errors (needed for inference, not for fitting OLS)
- No perfect multicollinearity

## Pros and cons

| Advantages | Disadvantages |
|---|---|
| Simple and interpretable | Misses non-linear patterns |
| Fast to train | Sensitive to outliers |
| Good baseline | Unstable coefficients under multicollinearity |