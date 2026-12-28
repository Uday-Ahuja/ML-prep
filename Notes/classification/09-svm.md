# Support Vector Machine

Finds the separating hyperplane with the largest margin.

$$w^Tx+b=0, \qquad \hat y=sign(w^Tx+b)$$

- $w$: weight vector
- $b$: bias

Support vectors are the training points on or inside the margin. They define the boundary.

Hard margin (separable data):
$$\min \tfrac12\lVert w\rVert^2 \quad \text{subject to } y_i(w^Tx_i+b)\ge1$$

Soft margin:
$$\min \tfrac12\lVert w\rVert^2+C\sum\xi_i \quad \text{subject to } y_i(w^Tx_i+b)\ge1-\xi_i,\ \xi_i\ge0$$

- $\xi_i$: margin violation
- $C$: penalty on violations

Margin width $=2/\lVert w\rVert$.

Example: $w=(3,4)$, $b=-5$, $x=(1,1)$. Score $=2$, so class $+1$. Distance to boundary $=2/5=0.4$. Margin width $=0.4$.

| Parameter | Low | High |
|---|---|---|
| $C$ | Wider margin, more violations | Fits training data strictly |
| $\gamma$ (RBF) | Smooth boundary | Irregular boundary |

Kernels give non-linear boundaries: linear, polynomial, RBF $K(x,z)=e^{-\gamma\lVert x-z\rVert^2}$.

| Advantages | Disadvantages |
|---|---|
| Good in high dimensions | Needs scaling and tuning |
| Depends mainly on support vectors | Slow on large data |
| Non-linear with kernels | No direct probabilities |