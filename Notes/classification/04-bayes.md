# Probability and Classification

## Bayes' rule
$$P(C_k\mid x)=\frac{P(x\mid C_k)P(C_k)}{P(x)}$$

- $P(C_k)$: prior
- $P(x\mid C_k)$: likelihood (class-conditional)
- $P(x)$: evidence
- $P(C_k\mid x)$: posterior

Example: $P(spam)=0.3$, $P(free\mid spam)=0.6$, $P(free\mid ham)=0.1$
$$P(spam\mid free)=\frac{0.18}{0.18+0.07}=0.72$$

## Bayes optimal decision
With equal error costs, choose the class with the highest posterior. No classifier has lower expected error if the true distributions are known. The remaining error is the Bayes error.

With unequal costs, choose the action with minimum expected loss:
$$R(a\mid x)=\sum_k L(a,C_k)P(C_k\mid x)$$

- $L(a,C_k)$: cost of action $a$ when the class is $C_k$

Example: marking ham as spam costs 5, missing spam costs 1. Risk of "spam" $=5(0.28)=1.4$. Risk of "ham" $=1(0.72)=0.72$. Choose ham.

## Naive Bayes
Assumes features are independent given the class.
$$\hat y=\arg\max_k P(C_k)\prod_{j=1}^{n}P(x_j\mid C_k)$$

Example: add $P(win\mid spam)=0.4$, $P(win\mid ham)=0.05$.
Spam score $=0.3(0.6)(0.4)=0.072$. Ham score $=0.7(0.1)(0.05)=0.0035$. $P(spam)=0.954$.

Laplace smoothing stops one unseen word making the product zero:
$$P(w\mid C)=\frac{count(w,C)+1}{N_C+V}$$

- $N_C$: total words in class $C$
- $V$: vocabulary size

Example: count 0, $N_C=100$, $V=50$ gives $1/150$.

| Variant | Features |
|---|---|
| Gaussian | Continuous |
| Multinomial | Word counts |
| Bernoulli | Present/absent |

## Gaussian class-conditional
$$p(x\mid C_k)=\frac{1}{\sqrt{2\pi\sigma_k^2}}\exp\left(-\frac{(x-\mu_k)^2}{2\sigma_k^2}\right)$$

- $\mu_k,\sigma_k^2$: mean and variance of the feature in class $k$

Example: $\mu_0=2$, $\mu_1=6$, $\sigma=1$, equal priors. The boundary is $x=4$, so $x=3$ is class 0.

Equal variance gives a linear boundary. Unequal variance gives a quadratic one.

## Pros and cons of Naive Bayes

| Advantages | Disadvantages |
|---|---|
| Very fast | Independence rarely holds |
| Works with little data | Probabilities are often overconfident |
| Good for text | Gaussian form may not fit the data |

## Decision rules
ML: $\arg\max_k P(x\mid C_k)$. MAP: $\arg\max_k P(x\mid C_k)P(C_k)$.

Cost threshold: predict positive if $p>\frac{C_{FP}}{C_{FP}+C_{FN}}$. With costs 100 and 10, $p>0.909$.

Reject option: send the case to a human when no posterior is high enough.

## Generative vs discriminative

| | Generative | Discriminative |
|---|---|---|
| Learns | $P(x\mid C)$, $P(C)$ | $P(C\mid x)$ or boundary |
| Examples | Naive Bayes | Logistic regression, SVM |

## Log scores
$$\ln P(C)+\sum_j\ln P(x_j\mid C)$$
Avoids numerical underflow.

Categorical NB handles discrete categories such as Outlook.

## Covariance and boundary

| Covariance | Boundary |
|---|---|
| Shared | Linear |
| Class-specific | Quadratic |
| Diagonal per class (Gaussian NB) | Usually quadratic |