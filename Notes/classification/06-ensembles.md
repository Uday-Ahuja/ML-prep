# Ensemble Methods

Combine several models to get better predictions than one.

## Bagging
1. Draw $B$ bootstrap samples (with replacement).
2. Train one model on each, in parallel.
3. Majority vote (classification) or average (regression).

It mainly reduces variance. A large bootstrap sample holds about 63.2% of the unique rows. The rest are out-of-bag and can estimate error.

$$Var=\rho\sigma^2+\frac{1-\rho}{B}\sigma^2$$

- $\sigma^2$: variance of one model
- $\rho$: correlation between models
- $B$: number of models

Example: $\sigma^2=1,\rho=0.2,B=10$ gives $0.28$.

## Random forest
Bagged trees plus a random subset of features at each split (often $\sqrt p$ for classification, $p$ = number of features). This lowers the correlation between trees.

## Boosting
Models are trained one after another, each correcting earlier errors. It mainly reduces bias.

### AdaBoost (labels $-1,+1$)
$$err=\sum_{wrong}w_i, \qquad \alpha=\frac12\ln\frac{1-err}{err}, \qquad w_i\leftarrow\frac{w_ie^{-\alpha y_ih(x_i)}}{Z}$$

- $w_i$: sample weight
- $\alpha$: the model's vote weight
- $h(x_i)$: its prediction
- $Z$: normalizer

Example: 10 samples, weight 0.1 each, 3 wrong. $err=0.3$, $\alpha=0.424$. New weights: $0.167$ for wrong, $0.071$ for correct.

Final: $H(x)=sign\left(\sum_t\alpha_th_t(x)\right)$

### Gradient boosting
$$F_t(x)=F_{t-1}(x)+\eta h_t(x)$$

- $h_t$: tree fitted to the negative gradient of the loss
- $\eta$: learning rate

Example: $F=50$, target $60$, residual $10$. If the tree predicts $10$ and $\eta=0.1$, new $F=51$.

## Comparison

| | Bagging | Random forest | Boosting |
|---|---|---|---|
| Training | Parallel | Parallel | Sequential |
| Main effect | Lower variance | Lower variance | Lower bias |
| Features per split | All | Random subset | Usually all |
| Noise sensitivity | Low | Low | Higher |
| Overfitting with more trees | Unlikely | Unlikely | Possible |

Ensembles are usually more accurate than one tree but harder to interpret.

## Voting
Hard voting takes the majority class. Soft voting averages probabilities.

Example: $P(class\ 1)=0.9,0.4,0.4$. Hard vote gives 0. Soft vote averages 0.567, so 1.

## Tuning
Grid search tries every combination. Random search samples them. Nested CV gives a less biased score when tuning on small data.

| Model | Tune |
|---|---|
| Tree | Depth, leaf size, pruning |
| Random forest | Trees, features per split |
| Boosting | Learning rate, trees, depth |
| SVM | $C$, kernel, $\gamma$ |