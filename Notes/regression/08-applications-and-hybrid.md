# Applications, Case Studies and Hybrid Regression

## Applications

| Problem | Suitable methods |
|---|---|
| House prices | Multiple linear, Ridge, Lasso |
| Sales and demand forecasting | Linear, polynomial |
| Loan default (yes/no) | Logistic |
| Disease risk from test results | Logistic, L1 penalty for feature selection |
| Electricity load (temperature, time) | Polynomial, KNN |
| Crop yield (rainfall, fertiliser) | Ridge, kernel |

Loan default and disease risk are classification problems, solved with logistic regression.

## How to write a case study
1. Define the problem and target.
2. Collect and describe the data.
3. Split into train and test.
4. Explore the training data: scatter plots, correlation, outliers.
5. Preprocess: fill missing values, one-hot encode, scale. Fit these on training data only (inside each CV fold).
6. Select features (filter methods or Lasso).
7. Train several models: linear, Ridge, Lasso, KNN.
8. Tune $\lambda$, degree or $K$ with cross-validation.
9. Choose the model using CV, then report it on the test set once.
10. Interpret coefficients and state limitations.

## Example: flat prices in Pune
- Target: price
- Inputs: area, bedrooms, distance to station, building age, locality
- Preprocessing: median for missing age, scale numeric columns, one-hot encode locality
- Models: linear, Ridge, Lasso, KNN, compared with 5-fold CV
- Report: test RMSE and the meaning of the main coefficients

Residual check: a curve suggests missed non-linearity; a funnel suggests non-constant variance.

## Hybrid regression
Combines methods so that one covers another's weakness.

| Hybrid | How it works | Watch out for |
|---|---|---|
| Linear + KNN on residuals | Linear captures trend, KNN captures local pattern | Overfits with small $K$ |
| Polynomial + Ridge/Lasso | Curves with controlled complexity | Needs scaling |
| Lasso, then kernel/KNN | Fewer dimensions for distance methods | May drop non-linear features |
| Stacking | Meta-model combines base predictions | Use out-of-fold predictions |
| Mixture of experts | Gating function weights simple models by input region | Harder to train |
| Elastic Net | L1 + L2 penalties | Two parameters to tune |

Residual hybrid: $\hat y=\hat y_{linear}+\hat r$. If $\hat y_{linear}=50$ and $\hat r=3$, then $\hat y=53$.

## Quick revision
- Gradient descent update for linear and logistic regression
- Why logistic regression uses log loss instead of squared error
- Ridge vs Lasso: penalty, zeros, selection, correlated features
- Bias-variance curve and where a good $\lambda$ sits
- K-fold CV with a numerical average
- Soft-thresholding and coordinate descent
- KNN prediction and the effect of $K$
- Distance metrics and scaling
- One case study and one hybrid technique