# Polynomial Regression and Overfitting

## Polynomial regression
$$h_\theta(x)=\theta_0+\theta_1x+\theta_2x^2+\dots+\theta_dx^d$$

- $d$: degree of the polynomial
- $\theta_j$: coefficient of $x^j$

Use it when the data curves. It is still linear regression because the model is linear in $\theta$, so OLS and gradient descent apply.

Example: $\theta=(1,2,0.5)$ and $x=2$ gives $\hat y = 1+4+2 = 7$.

Scale the features, since $x$, $x^2$ and $x^3$ have very different ranges.

| Advantages | Disadvantages |
|---|---|
| Fits curves | High degree overfits |
| Easy to implement | Poor extrapolation |
| Closed-form solution exists | Sensitive to outliers |

## Underfitting and overfitting

| | Underfitting | Good fit | Overfitting |
|---|---|---|---|
| Model | Too simple | Right complexity | Too complex |
| Train error | High | Low | Very low |
| Test error | High | Low | High |
| Bias | High | Balanced | Low |
| Variance | Low | Balanced | High |

Fix underfitting: add features, raise the degree, reduce regularization.

Fix overfitting: get more data, lower the degree, select features, regularize.