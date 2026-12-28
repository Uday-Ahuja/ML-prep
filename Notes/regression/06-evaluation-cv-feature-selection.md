# Evaluation, Bias-Variance, Cross-Validation and Feature Selection

## Metrics
$$MAE=\frac1m\sum|y_i-\hat y_i| \qquad MSE=\frac1m\sum(y_i-\hat y_i)^2 \qquad RMSE=\sqrt{MSE}$$

$$R^2=1-\frac{SSE}{SST}, \quad SSE=\sum(y_i-\hat y_i)^2, \quad SST=\sum(y_i-\bar y)^2$$

$$R^2_{adj}=1-(1-R^2)\frac{m-1}{m-p-1}$$

- $m$: samples
- $p$: predictors
- $\bar y$: mean of actual values

| Metric | Use |
|---|---|
| MAE | Robust to outliers, same units as $y$ |
| MSE | Penalizes large errors, squared units |
| RMSE | Penalizes large errors, same units as $y$ |
| $R^2$ | Share of variance explained |
| Adjusted $R^2$ | Comparing models with different feature counts |

Training $R^2$ never falls when you add a feature to OLS. Adjusted $R^2$ can fall. Test $R^2$ can be negative.

Example: $y=(2,4,5)$, $\hat y=(2.167,3.667,5.167)$

MAE $=0.222$, MSE $=0.056$, RMSE $=0.236$, $R^2=0.964$, adjusted $R^2=0.929$

## Bias-variance trade-off
$$E[(y-\hat f(x))^2]=Bias^2+Variance+\sigma^2$$

- Bias: error from wrong assumptions
- Variance: change in predictions across training sets
- $\sigma^2$: irreducible noise

More complexity usually lowers bias and raises variance.

## Cross-validation
K-fold: split into $K$ parts, train on $K-1$, test on the remaining one, repeat $K$ times.

$$CV=\frac1K\sum_{k=1}^{K}Error_k$$

Example: fold MSEs $4,5,3,6,2$ give $CV=4$.

LOOCV is K-fold with $K=m$.

| | K-fold (5 or 10) | LOOCV |
|---|---|---|
| Models trained | $K$ | $m$ |
| Cost | Lower | High |
| Bias of estimate | Slightly higher | Very low |
| Variance of estimate | Usually lower | Can be high |

Use CV to choose $\lambda$, degree and $K$ in KNN. Keep a separate test set for the final score. Fit scalers on the training folds only, otherwise data leaks.

## Feature selection

| Method | Idea | Example |
|---|---|---|
| Filter | Rank features by a statistic | Correlation |
| Wrapper | Train models on feature subsets | Forward, backward, RFE |
| Embedded | Selection during training | Lasso |

Forward selection starts empty and adds the best feature. Backward elimination starts full and removes the weakest.