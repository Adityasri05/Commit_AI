# Hybrid Retrieval and Rank Fusion for RAG

Retrieval-augmented generation depends on finding evidence that answers a query. Dense vector search captures semantic similarity, while lexical search is strong for exact terms, identifiers, names, and rare tokens. Hybrid retrieval combines their complementary strengths.

## Retrieval channels

- **Dense retrieval:** Embeddings map queries and passages into a vector space and find paraphrases or related concepts.
- **Sparse/lexical retrieval:** BM25 or another term-based method rewards useful term matches and handles exact wording.
- **Metadata filtering:** Restricts candidates by tenant, permissions, date, document type, or product scope. Apply authorization filters before exposing retrieved text to the model.

## Reciprocal Rank Fusion

Different retrievers produce scores on different scales, so directly adding raw scores can be misleading. Reciprocal Rank Fusion combines rankings:

RRF(d) = sum_i 1 / (k + rank_i(d))

Here rank_i(d) is the rank of document d in retriever i and k is a smoothing constant. Documents appearing near the top of multiple lists receive a higher fused score.

## Practical pipeline

1. Normalize and classify the query.
2. Run dense and lexical retrieval in parallel.
3. Apply tenant and access-control filters.
4. Fuse candidate rankings with RRF.
5. Optionally rerank the shortlist with a cross-encoder.
6. Deduplicate overlapping chunks and preserve source metadata.
7. Pass only relevant evidence to generation.

## Evaluation

Create query sets with known relevant documents. Measure Recall@k, MRR, nDCG, and answer-level groundedness. Break down results for exact identifiers, paraphrases, acronyms, and long natural-language questions.

## Common pitfalls

- Merging raw BM25 and cosine scores without calibration.
- Letting one retriever dominate because its candidate list is much longer.
- Losing source IDs or permission metadata during fusion.
- Retrieving adjacent chunks that repeat the same passage.
- Evaluating only generated answers and not retrieval quality.

## Practice

Build a small corpus with product IDs and descriptive text. Compare dense-only, BM25-only, and RRF hybrid retrieval on exact-ID and paraphrase queries.

## References

- [Reciprocal Rank Fusion paper](https://doi.org/10.1145/1571941.1572114)
- [Elasticsearch RRF documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html)

**Key takeaway:** Dense and lexical retrieval fail in different ways. Fuse rankings, preserve access controls, and evaluate retrieval separately from generation.
