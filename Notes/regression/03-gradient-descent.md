# Gradient Descent

An iterative method that moves parameters against the gradient to reduce $J(\theta)$.

## Update rule
$$\theta_j := \theta_j - \alpha \frac{\partial J}{\partial \theta_j}$$

$$\frac{\partial J}{\partial \theta_j} = \frac{1}{m}\sum_{i=1}^{m}\left(h_\theta(x^{(i)}) - y^{(i)}\right)x_j^{(i)}$$

Vector form:
$$\theta := \theta - \frac{\alpha}{m}X^T(X\theta - y)$$

- $\alpha$: learning rate
- $\partial J/\partial\theta_j$: slope of the cost along $\theta_j$
- $x_0^{(i)} = 1$

Update all parameters simultaneously.

## Worked example (one iteration)
Data: $x=(1,2,3)$, $y=(2,4,5)$, start $\theta=(0,0)$, $\alpha=0.1$

Errors $h - y$: $(-2,-4,-5)$

Gradient for $\theta_0$: $-11/3 = -3.667$

Gradient for $\theta_1$: $-25/3 = -8.333$

New $\theta_0 = 0.367$, new $\theta_1 = 0.833$

Cost falls from $7.5$ to about $1.51$.

## Learning rate

| $\alpha$ | Behaviour |
|---|---|
| Too small | Very slow convergence |
| Suitable | Cost decreases steadily |
| Too large | Overshoots, oscillates or diverges |

Stop when the change in $J$ or the gradient is below a tolerance, or at maximum iterations. Plot $J$ against iterations to check.

The squared-error cost of linear regression is convex, so it has no bad local minima.

## Variants

| Variant | Samples per update | Trait |
|---|---|---|
| Batch | All $m$ | Stable, slow on large data |
| Stochastic | 1 | Fast, noisy |
| Mini-batch | Small batch | Balance of both |

## Gradient Descent vs Normal Equation

| | Gradient Descent | Normal Equation |
|---|---|---|
| Learning rate | Needed | Not needed |
| Iterations | Many | None |
| Large $n$ | Works well | Expensive |
| Feature scaling | Helps a lot | Not needed |