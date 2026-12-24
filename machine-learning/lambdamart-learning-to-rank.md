# LambdaMART: Learning to Rank

Learning to rank orders candidates for a query rather than predicting an isolated label. It is used in search, recommendations, job matching, and retrieval.

## Ranking data and metrics

Each query has a group of candidate documents with graded relevance labels. Discounted cumulative gain rewards relevant items near the top:

    DCG@k = sum_i (2^rel_i - 1) / log2(i + 1)

NDCG divides this by the ideal ordering's DCG. Always preserve query groups when splitting data: candidates from one query must not leak across train and test.

## How LambdaMART works

LambdaMART combines gradient-boosted decision trees with LambdaRank-style pairwise gradients. It considers pairs of candidates whose relevance differs, estimates how swapping them changes NDCG, and weights the gradient by that metric impact. Trees are fitted iteratively to these pseudo-gradients.

Workflow:
1. Build query groups and relevance grades.
2. Initialize candidate scores.
3. Compute pairwise gradients weighted by ranking impact.
4. Fit a regression tree and update scores.
5. Repeat, selecting rounds using query-grouped validation.

With LightGBM, use the lambdarank objective and pass group sizes in the exact row order. Group sizes must sum to the number of rows.

## Pitfalls and exercise

Clicks are biased by exposure and position; they are not ground-truth relevance. A high global score can hide poor rare-query performance. Compare against BM25 and report NDCG@1, @5, and @10 by query segment.

Exercise: train on a LETOR-style dataset, preserve query groups, and inspect queries with the largest ranking regressions.

References:
- Burges, From RankNet to LambdaRank to LambdaMART: https://www.microsoft.com/en-us/research/publication/from-ranknet-to-lambdarank-to-lambdamart-an-overview/
- LightGBM parameters: https://lightgbm.readthedocs.io/en/stable/Parameters.html

Key takeaway: ranking quality is query-level and position-sensitive; preserve groups throughout training and evaluation.
