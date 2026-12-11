# Retrieval Diversity with Maximal Marginal Relevance

Vector search can return near-duplicate chunks from one source. Maximal Marginal Relevance (MMR) balances query relevance with novelty:

    score(d) = lambda * sim(d, query)
               - (1-lambda) * max(sim(d, s) for s in selected)

Greedy selection repeatedly adds the highest-scoring candidate. Larger lambda favors relevance; smaller values penalize redundancy more strongly.

## Workflow

1. Retrieve a candidate pool larger than the final context budget.
2. Normalize vectors consistently if using cosine similarity.
3. Select diverse candidates greedily.
4. Preserve mandatory access-control filters.
5. Tune lambda on labeled queries.

## Evaluation and pitfalls

Compare Recall@k/MRR with source coverage, diversity, answer correctness and citation quality. A more diverse set is not automatically better; irrelevant novelty can hurt answers.

MMR cannot recover evidence absent from the candidate pool. Similarity scores from different embedding models are not directly comparable. Deduplication removes repeats, while MMR optimizes a relevance-diversity trade-off.

Reference: [Carbonell & Goldstein, MMR (1998)](https://www.cs.cmu.edu/~jgc/publication/The_Use_MMR_Diversity_Based_LTMIR_1998.pdf)
