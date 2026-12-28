# Decision Trees

Splits data by feature tests until the leaves are mostly one class.

- Root: first test
- Internal node: test
- Leaf: predicted class

## Impurity
$$H=-\sum_k p_k\log_2p_k \qquad Gini=1-\sum_k p_k^2$$

- $p_k$: fraction of class $k$ in the node

Both are 0 for a pure node. For two balanced classes, $H=1$ and $Gini=0.5$.

## Information gain
$$IG=H(parent)-\sum_v\frac{n_v}{n}H(child_v)$$

- $n$: samples in the parent
- $n_v$: samples in child $v$

Choose the split with the highest gain.

## Worked example
Play tennis: 9 yes, 5 no, so $H=0.940$. Split on Outlook:

| Value | Yes | No | Entropy |
|---|---|---|---|
| Sunny | 2 | 3 | 0.971 |
| Overcast | 4 | 0 | 0 |
| Rain | 3 | 2 | 0.971 |

Weighted entropy $=0.694$, so $IG\approx0.247$.

## Gain ratio
Information gain favours features with many values.
$$GainRatio=\frac{IG}{SplitInfo}, \qquad SplitInfo=-\sum_v\frac{n_v}{n}\log_2\frac{n_v}{n}$$

Here $SplitInfo=1.577$, so gain ratio $\approx0.157$.

## Algorithms

| Algorithm | Criterion | Splits | Handles |
|---|---|---|---|
| ID3 | Information gain | Multiway | Categorical |
| C4.5 | Gain ratio | Multiway | Categorical, continuous, missing |
| CART | Gini (classification), MSE (regression) | Binary | Both |

## Stopping and pruning
Pre-pruning: limit depth, minimum samples per leaf, minimum gain.
Post-pruning: grow fully, then remove branches that do not help on validation data.

| Advantages | Disadvantages |
|---|---|
| Easy to interpret | Overfits when deep |
| No scaling needed | Unstable to small data changes |
| Captures non-linearity | Greedy, so not globally optimal |

## Gini reduction and other points
Gini(parent) minus weighted Gini(children). For Outlook: $0.459-0.343=0.116$.

Numeric features: test thresholds midway between sorted values.

Leaf class probability = class count / rows in leaf.

Regression tree: a leaf predicts the mean. Targets 400 and 440 give 420.