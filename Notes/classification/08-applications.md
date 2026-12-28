# Applications of Classification

## Face detection
Task: decide whether an image window contains a face. This is detection, not recognition (whose face).

Viola-Jones:
1. Haar-like features
2. Integral image for fast computation
3. AdaBoost to select features
4. Cascade that rejects non-faces early

Modern detectors use CNNs.

## NLP
Tasks: sentiment, topic, intent.
Pipeline: clean, tokenize, convert to vectors (bag of words, TF-IDF, embeddings), classify.

$$tfidf(t,d)=tf(t,d)\cdot\ln\frac{N}{df(t)}$$

- $tf$: count of term $t$ in document $d$
- $N$: number of documents
- $df$: documents containing $t$

Example: $tf=3,N=100,df=10$ gives $6.91$.

## Market segmentation
1. Cluster customers (K-Means) on age, spend, frequency.
2. Name the segments.
3. Train a classifier to assign new customers.

Step 1 is unsupervised. Step 3 is classification.

## Spam filtering
Data: labelled emails. Features: words, links, sender.
Models: Multinomial Naive Bayes, logistic regression.
Metric: precision matters, since losing a real email is costly.
Challenge: spammers change wording, so retrain regularly.