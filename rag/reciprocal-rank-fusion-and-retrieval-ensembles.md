# Reciprocal Rank Fusion for Hybrid Retrieval

Keyword search (BM25) handles exact names and rare terms well; dense vector search can find semantic matches. Their raw scores are not directly comparable. Reciprocal Rank Fusion combines ranked lists by rank:

\[
RRF(d)=\sum_{r\in R}\frac{1}{k+rank_r(d)}
\]

A document absent from a list contributes zero. k is a smoothing constant, commonly 60.

## Minimal implementation
```python
from collections import defaultdict

def rrf(rankings, k=60):
    scores = defaultdict(float)
    for ranking in rankings:  # best result first
        for rank, doc_id in enumerate(ranking, start=1):
            scores[doc_id] += 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda x: x[1], reverse=True)

print(rrf([["p7", "p2", "p9"], ["p2", "p4", "p7"]]))
```

## Pipeline and evaluation
Run lexical and vector retrieval in parallel, fuse candidates, optionally rerank with a cross-encoder, then apply authorization and freshness filters. Compare BM25, dense and fused retrieval using Recall@K, MRR and nDCG on labelled queries. Slice by exact identifiers, paraphrases and rare terms. Measure latency too.

## Pitfalls
RRF cannot rescue poor candidate lists. Tune candidate depth and k on held-out queries. Deduplicate by canonical chunk ID. Access control must be enforced before returning content.

## References
- Cormack, Clarke & Buettcher, RRF (2009): https://doi.org/10.1145/1571941.1572114
- Elasticsearch RRF: https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
