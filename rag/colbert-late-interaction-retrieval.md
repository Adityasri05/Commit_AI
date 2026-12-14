# ColBERT: Late-Interaction Retrieval

## From one vector to token vectors

A typical dense retriever compresses a query and a document into one vector each, then compares them with cosine or dot-product similarity. This is efficient, but a single vector can blur multiple entities, technical terms, and fine-grained matches.

ColBERT uses **late interaction**: encode query and document into token-level vectors independently, then compare them at scoring time. This retains more token-level matching detail than a single-vector representation while allowing document representations to be precomputed.

## MaxSim scoring

Let query token vectors be \(Q=(q_1,\ldots,q_m)\), and document token vectors be \(D=(d_1,\ldots,d_n)\). A simplified score is

\[
Score(Q,D)=\sum_{i=1}^{m}\max_{1\leq j\leq n} q_i^T d_j
\]

Each query token receives credit for its best-matching document token. Implementations may normalize vectors, mask punctuation or special tokens, and apply additional details.

## Retrieval pipeline

1. Encode and store token vectors for each document passage.
2. Use an efficient candidate-generation/indexing strategy to find promising passages.
3. Compute or refine MaxSim scores for candidates.
4. Return top passages to the downstream RAG system.
5. Evaluate retrieval separately from answer generation.

## Trade-offs

- **Quality:** token-level matching can preserve exact terms and compositional evidence.
- **Storage:** multiple vectors per passage require substantially more memory than one vector.
- **Latency:** scoring many token vectors can be expensive; candidate pruning is important.
- **Operations:** index format, model version, tokenization, and passage boundaries must stay aligned.

ColBERT is not the same as a cross-encoder. A cross-encoder jointly processes each query-document pair; late interaction encodes them independently and combines token similarities afterward.

## Evaluation

Use the same query set and corpus for a single-vector baseline, BM25, and late-interaction retrieval. Report Recall@k, MRR, nDCG, index size, indexing time, and query latency. Include exact-match and paraphrased queries.

## Practice

Inspect token-level matches for a query containing two constraints, such as a library name and a version. Determine whether the top passage satisfies both constraints rather than matching only one salient word.

## References

- [Khattab & Zaharia (2020), ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://arxiv.org/abs/2004.12832)
- [ColBERT project](https://github.com/stanford-futuredata/ColBERT)
