# Regression Fundamentals

## Predictive modelling
Learning a function from past data to predict an unknown outcome:

$$y = f(x) + \epsilon$$

- $y$: target
- $x$: input features
- $f$: the relationship we estimate
- $\epsilon$: noise the features cannot explain

Regression predicts a numeric target. Classification predicts a class label.

## Types of variables

| Type | Meaning | Example | Encoding |
|---|---|---|---|
| Continuous | Any value in a range | Height | Use directly, scale if needed |
| Discrete | Countable | Number of rooms | Use directly |
| Nominal | Unordered categories | City | One-hot |
| Ordinal | Ordered categories | Low, medium, high | Integer codes in order |
| Binary | Two values | Yes/No | 0/1 |

Independent variables are the inputs. The dependent variable is the output.

With an intercept, a category with $k$ levels needs $k-1$ dummy columns. Using all $k$ causes perfect multicollinearity (the dummy variable trap).

## Why use regression
- Predict values (house price)
- Measure how strongly each input relates to the output
- Forecast trends

A coefficient shows association. It does not prove causation.

## Types of regression

| Type | Use when |
|---|---|
| Simple linear | One input, straight-line trend |
| Multiple linear | Several inputs, linear effect |
| Polynomial | Curved trend |
| Logistic | Target is a class (a classifier despite the name) |
| Ridge | Correlated features, overfitting |
| Lasso | Many irrelevant features |
| Elastic Net | Correlated features and feature selection both matter |
| KNN / Kernel | Unknown shape, local patterns |

## Selecting a model
1. Check the target type.
2. Plot the data to see linear or curved behaviour.
3. Check the number of features against the number of samples.
4. Check for multicollinearity and outliers.
5. Compare candidates with cross-validation.
6. Prefer the simpler model when errors are similar.