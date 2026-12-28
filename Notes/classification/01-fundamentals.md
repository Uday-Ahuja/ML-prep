# Classification Fundamentals

## Supervised learning
Learn a mapping from inputs $x$ to a known label $y$, then predict labels for new inputs.

| | Regression | Classification |
|---|---|---|
| Output | Number | Class |
| Example | Price | Spam or not |
| Metrics | MSE, $R^2$ | Accuracy, F1 |

| Type | Meaning | Example |
|---|---|---|
| Binary | Two classes | Disease: yes/no |
| Multiclass | One of 3+ classes | Digit 0 to 9 |
| Multilabel | Several labels at once | News tags |

## Good and bad classifiers

| Good | Bad |
|---|---|
| Low error on unseen data | Good only on training data |
| Balanced bias and variance | Underfits or overfits |
| Works on minority classes | Always predicts the majority class |
| Stable across samples | Changes a lot with small data changes |

With 95 healthy and 5 sick patients, predicting "healthy" for everyone gives 95% accuracy and catches no sick patient.

## Decision boundary
The surface where the predicted class changes.

| Classifier | Boundary |
|---|---|
| Logistic regression | Linear in the features used |
| KNN | Irregular, non-linear |
| Decision tree | Axis-parallel steps |
| Gaussian Bayes, equal covariance | Linear |
| Gaussian Bayes, unequal covariance | Quadratic |

## Workflow and preprocessing
Define, collect, split, preprocess, train, tune, test once, monitor.

| Issue | Treatment |
|---|---|
| Missing numbers | Median imputation |
| Missing categories | "Unknown" or mode |
| Skewed values | Log transform |
| Duplicates | Remove before splitting |
| ID columns | Drop |

Feature selection keeps original features. Feature extraction creates new ones (PCA, SVD, TF-IDF).