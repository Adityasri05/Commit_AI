# Retrieval Ablation and Error Analysis for RAG

## Why ablate retrieval?
A RAG answer can fail because the corpus is incomplete, chunking is poor, embeddings miss relevant text, filters remove evidence, ranking is weak, context packing drops passages, or the generator misuses evidence. Change one component at a time to identify the cause.

## Build a labelled retrieval set
For each query, record expected relevant passage IDs, query category, difficulty, access scope, and whether the answer exists in the corpus. Keep evaluation labels separate from corpus construction.

## Metrics
- **Recall@k:** fraction of known relevant passages found in top k.
- **Precision@k:** fraction of top-k results that are relevant.
- **MRR:** average reciprocal rank of the first relevant result.
- **nDCG@k:** ranking quality with graded relevance.
- **Coverage:** fraction of answerable queries for which sufficient evidence is retrieved.

High retrieval recall does not guarantee a faithful answer; evaluate generation separately.

## Ablation sequence
1. Freeze corpus, queries and generator.
2. Compare lexical, dense and hybrid retrieval.
3. Change one variable: chunk size, overlap, embedding model, filters, reranker or top-k.
4. Inspect per-query failures, not only aggregate scores.
5. Freeze the retrieval configuration before generator evaluation.

## Error taxonomy
- Corpus gap: source lacks the answer.
- Recall failure: evidence exists but is not retrieved.
- Ranking failure: evidence is too low in the result list.
- Context failure: truncation or packing drops evidence.
- Generation failure: evidence is present but answer is unsupported.
- Policy failure: evidence is outside caller authorization.

Record configuration, Recall@5, MRR, nDCG@10, latency, token count and representative failures.

## Pitfalls
- Incomplete relevance labels distort recall.
- Duplicate chunks inflate apparent retrieval success.
- Global averages hide weak languages or document types.
- Tuning on final test queries causes evaluation leakage.

## Further reading
- BEIR benchmark: https://github.com/beir-cellar/beir
- RAGAS documentation: https://docs.ragas.io/

**Practice:** Label 30 questions for a small corpus and run one-factor-at-a-time retrieval ablations.