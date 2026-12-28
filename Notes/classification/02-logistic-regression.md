# Logistic Regression

A linear classifier that outputs a probability.

## Hypothesis
$$h_\theta(x)=\sigma(z)=\frac{1}{1+e^{-z}}, \qquad z=\theta^Tx$$

- $\theta$: parameters
- $x$: features, with $x_0=1$
- $h_\theta(x)$: $P(y=1\mid x)$

Predict 1 if $h_\theta(x)\ge t$. With $t=0.5$ the boundary is $\theta^Tx=0$.

Example: $\theta=(-4,2)$, $x=3$: $z=2$, $h=0.881$, so class 1. Boundary: $x=2$.

Log-odds are linear: $\ln\frac{p}{1-p}=\theta^Tx$

## Maximum likelihood
Choose parameters that make the observed data most probable.

$$L(\theta)=\prod_{i=1}^{m}h_i^{y_i}(1-h_i)^{1-y_i}$$

- $m$: samples
- $y_i\in\{0,1\}$: true label
- $h_i$: predicted probability for sample $i$

Small example: 3 heads in 4 tosses. $L(p)=p^3(1-p)$ is maximum at $p=0.75$.

## Cost function (log loss)
Negative average log-likelihood:
$$J(\theta)=-\frac1m\sum\left[y_i\ln h_i+(1-y_i)\ln(1-h_i)\right]$$

With $h=0.881$: loss is $0.127$ if $y=1$ and $2.127$ if $y=0$. Confident wrong answers cost more.

Why not squared error: with a sigmoid it is non-convex, and gradients become very small when the model is confidently wrong. Log loss is convex.

## Gradient descent
Since $\sigma'(z)=\sigma(z)(1-\sigma(z))$:
$$\frac{\partial J}{\partial\theta_j}=\frac1m\sum(h_i-y_i)x_{ij}$$
$$\theta_j:=\theta_j-\alpha\frac{\partial J}{\partial\theta_j}$$

The form matches linear regression, but $h$ is different.

Example: $x=(1,2,3)$, $y=(0,1,1)$, $\theta=(0,0)$, $\alpha=0.1$
Errors: $(0.5,-0.5,-0.5)$
Gradients: $(-0.167,-0.667)$
New $\theta=(0.0167,0.0667)$

## Regularization
$$J_{reg}=J+\frac{\lambda}{2m}\sum_{j=1}^{n}\theta_j^2 \quad (L2) \qquad J_{reg}=J+\frac{\lambda}{m}\sum_{j=1}^{n}|\theta_j| \quad (L1)$$

- $\lambda$: penalty strength
- $n$: features ($\theta_0$ is not penalized)

L2 shrinks weights. L1 can make them zero.

## Multiclass
One-vs-Rest: train one binary classifier per class and pick the highest score.

One-vs-One: train $K(K-1)/2$ classifiers and vote.

Softmax:
$$P(y=k\mid x)=\frac{e^{z_k}}{\sum_{j=1}^{K}e^{z_j}}$$

- $z_k=\theta_k^Tx$: score of class $k$
- $K$: number of classes

Loss: $-\ln P(\text{true class})$

Example: $z=(2,1,0)$ gives $(0.665,0.245,0.090)$. If class 1 is true, loss $=0.408$.

## Assumptions, pros and cons
Assumes independent samples, linear log-odds and little multicollinearity.

| Advantages | Disadvantages |
|---|---|
| Gives probabilities | Linear boundary without added features |
| Interpretable | Sensitive to multicollinearity |
| Fast | Weights grow without bound on perfectly separable data unless regularized |