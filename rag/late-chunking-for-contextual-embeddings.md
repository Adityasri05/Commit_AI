# Late Chunking for Contextual Document Embeddings

## The chunking problem

Traditional RAG often splits a document into chunks first and embeds each chunk independently. This can remove useful context: a sentence containing “it” may refer to an entity introduced several paragraphs earlier.

Late chunking changes the order:

1. Tokenize a larger document span.
2. Run the long-context embedding model over the full span to obtain token-level contextual representations.
3. Split token representations using the original chunk boundaries.
4. Pool token vectors within each chunk to create chunk embeddings.

Each chunk vector can therefore retain information from surrounding text that was visible to the encoder.

## Pooling formulation

For chunk token indices \(S\), a mean-pooled embedding is

\[
e_S=\frac{1}{|S|}\sum_{i\in S} h_i
\]

where \(h_i\) is the contextual token representation. Normalize the resulting vector if required by the retrieval index and embedding model contract.

## Why it can improve retrieval

A chunk about “the company” may be easier to retrieve when the encoder has already seen the company name in preceding context. This can help with pronouns, abbreviations, and locally incomplete passages.

Late chunking does not mean the final stored chunk contains the entire document. It means context is incorporated during encoding before chunk pooling.

## Implementation workflow

- Choose an embedding model that exposes token-level hidden states and supports the required input length.
- Preserve exact token offsets while defining chunk boundaries.
- Encode a document span that fits the model's actual context limit.
- Pool only tokens belonging to each chunk; exclude special tokens and padding.
- Store chunk text, source metadata, offsets, model version, and vector.
- Re-embed when model, pooling, or chunk-boundary policy changes.

## Pitfalls and evaluation

Late chunking cannot use context outside the encoder window. Very long documents may require overlapping windows, and boundary tokens need careful treatment. Mean pooling can dilute a small but important phrase. Some hosted embedding APIs return only one vector per input and cannot implement this method.

Compare conventional and late-chunked embeddings on the same corpus and query set. Measure Recall@k, MRR or nDCG, latency, token cost, and performance on queries that require cross-sentence context. Keep reranking and generation fixed during the ablation.

## Practice

Build a small corpus of technical passages with pronouns and abbreviations. Create standard chunk embeddings and late-chunked embeddings using a token-level encoder, then inspect nearest neighbors for context-dependent queries.

## References

- [Günther et al., Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models](https://arxiv.org/abs/2409.04701)
