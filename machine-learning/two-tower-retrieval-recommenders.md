# Two-Tower Retrieval for Recommender Systems

## Problem
A recommender may need to retrieve a few hundred candidates from millions of items before a more expensive ranking model runs. A two-tower model learns separate embeddings for a user/context and an item.

\[
u=f_\theta(x_{user}),\qquad v=g_\phi(x_{item}),\qquad s(u,v)=u^T v
\]

The item tower can be precomputed and indexed. At request time, compute the user vector and perform approximate nearest-neighbor search over item vectors.

## Training
A common objective is in-batch softmax / sampled cross-entropy. For a batch of matched pairs, each user's positive item is the target among candidate items:
\[
L=-\frac1B\sum_i \log \frac{\exp(u_i^Tv_i/\tau)}{\sum_j\exp(u_i^Tv_j/\tau)}.
\]
Temperature \(\tau\) controls score sharpness. Negative sampling is crucial: random negatives may be too easy; popularity-biased or hard negatives can improve discrimination but may introduce false negatives.

## Implementation outline
1. Build time-aware user and item features.
2. Train towers with a retrieval objective.
3. Normalize vectors if cosine similarity is intended.
4. Export item embeddings with stable item IDs.
5. Build an ANN index and retrieve top-K.
6. Apply business filters and a downstream ranker.

## Evaluate
Measure Recall@K, HitRate@K and candidate coverage on a chronological holdout. Compare against popularity and simple collaborative-filtering baselines. Track cold-start performance separately.

## Pitfalls
- A random split can leak future interactions.
- Item vectors become stale when item features or model weights change; version the index.
- Training negatives must match serving assumptions.
- Retrieval quality is not final recommendation quality: ranking, diversity and policy filters still matter.

## References
- TensorFlow Recommenders: https://www.tensorflow.org/recommenders
- Google recommendation systems overview: https://developers.google.com/machine-learning/recommendation
