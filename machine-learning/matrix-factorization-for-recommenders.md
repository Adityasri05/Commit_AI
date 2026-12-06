# Matrix Factorization for Recommender Systems

Matrix factorization is a collaborative-filtering method that represents users and items with compact latent vectors. It is useful when interaction data is sparse and item metadata is limited.

## 1. From ratings to latent factors

Let (R\in\mathbb{R}^{m\times n}) be a user-item matrix. Most entries are missing: a missing rating is not a zero rating. Approximate observed entries with
\[
\hat r_{ui}=\mu+b_u+b_i+p_u^Tq_i
\]
where \(\mu\) is the global mean, \(b_u,b_i\) are user/item biases, and \(p_u,q_i\in\mathbb{R}^k\) are latent factors.

Train only on observed interactions, minimizing squared error plus regularization:
\[
\sum_{(u,i)\in\Omega}(r_{ui}-\hat r_{ui})^2+
\lambda(\|p_u\|^2+\|q_i\|^2+b_u^2+b_i^2).
\]

## 2. Minimal implementation idea

With NumPy/PyTorch, initialize user and item embeddings, compute scores by elementwise product and sum, and optimize observed pairs in mini-batches. A practical data table is `(user_id, item_id, rating, timestamp)`.

For implicit feedback (clicks, views, purchases), do not treat every unobserved pair as a negative. Sample negatives carefully or use confidence-weighted objectives such as implicit ALS.

## 3. Evaluation

- Split interactions chronologically per user when predicting future behavior.
- Report Recall@K, NDCG@K or MAP@K for ranking; RMSE/MAE are appropriate for explicit rating prediction.
- Compare against popularity and user/item bias baselines.
- Measure catalog coverage and performance for cold-start users/items.

## 4. Common pitfalls

- Random row splitting can leak future interactions.
- High latent dimension can overfit sparse users.
- Popularity bias can dominate top-K recommendations.
- New users/items need metadata, onboarding, or a fallback recommender.

## Practice

Build a bias-only baseline, then add 8, 16 and 32 latent factors. Plot validation NDCG@10 against training time and inspect results for users with few interactions.

## References

- Koren, Bell & Volinsky, *Matrix Factorization Techniques for Recommender Systems* (Computer, 2009).
- [Surprise documentation](https://surpriselib.com/).