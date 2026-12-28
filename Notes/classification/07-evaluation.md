# Model Evaluation

## Confusion matrix

| | Predicted + | Predicted − |
|---|---|---|
| Actual + | TP | FN |
| Actual − | FP | TN |

FP is a Type I error. FN is a Type II error.

$$Accuracy=\frac{TP+TN}{TP+TN+FP+FN} \qquad Precision=\frac{TP}{TP+FP}$$
$$Recall=\frac{TP}{TP+FN} \qquad Specificity=\frac{TN}{TN+FP}$$
$$F1=\frac{2\cdot Precision\cdot Recall}{Precision+Recall}$$

Example: TP=40, FP=10, FN=5, TN=45
Accuracy 0.85, precision 0.80, recall 0.889, specificity 0.818, F1 0.842

| Priority | Metric | Case |
|---|---|---|
| Avoid false alarms | Precision | Spam filter |
| Avoid misses | Recall | Disease screening |
| Balance both | F1 | Imbalanced data |

## Thresholds
Raising the threshold never raises recall, and often raises precision.

Scores (true label): 0.9 (1), 0.7 (0), 0.6 (1), 0.3 (0)

| Threshold | Precision | Recall |
|---|---|---|
| 0.5 | 0.667 | 1.0 |
| 0.8 | 1.0 | 0.5 |

ROC plots TPR (recall) against FPR $=FP/(FP+TN)$. AUC is the chance a random positive scores above a random negative. Here it is $0.75$. With rare positives, also check the precision-recall curve.

## Stratified K-fold
Each fold keeps the overall class ratio.

Example: 90 negatives, 10 positives, 5 folds: each fold has 18 and 2.

Resample (such as SMOTE) only inside the training folds.

## Generalization and regularization

| | Underfit | Overfit |
|---|---|---|
| Error | Train and test both high | Train low, test high |
| Cause | High bias | High variance |
| Fix | More complexity, less penalty | More data, more penalty |

L2 shrinks weights. L1 can zero them and so selects features. Other selection methods: filter and wrapper.

## Class imbalance
- Class weights: $w_k=\frac{n}{K\,n_k}$. With 1000 samples, 2 classes and 100 minority, the weight is 5.
- Oversampling, SMOTE or undersampling, on training folds only.
- Threshold tuning.

## Macro and weighted F1
Macro averages class F1 equally. Weighted averages by class size.
Example: F1 of 0.9, 0.8, 0.4 gives macro 0.70.