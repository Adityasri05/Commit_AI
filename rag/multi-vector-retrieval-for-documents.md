# Multi-Vector Retrieval for Complex Documents

A single embedding per document can hide important detail. Multi-vector retrieval creates searchable representations for sections, paragraphs, tables, images or summaries while preserving links to the original source.

## Architecture

1. Parse a document into meaningful elements.
2. Embed each element or selected views.
3. Store vector ID, parent document ID, element type and source location.
4. Retrieve relevant elements.
5. Group by parent and fetch surrounding context.
6. Generate an answer with citations to original locations.

## Design decisions

Should vectors represent raw elements, captions or summaries? How are scores normalized across types? How are stale child vectors deleted after a source update? Which authorization filters must be enforced?

## Evaluation and pitfalls

Measure element Recall@k and MRR, parent-document recall, citation correctness, answer quality, latency and index size. Compare with a single-vector baseline.

Near-duplicate vectors can crowd out diverse evidence. Summaries may retrieve well but must not replace source evidence. Parent expansion can exceed context budgets. Every child record must inherit tenant and access-control metadata.

References: [LlamaIndex](https://docs.llamaindex.ai/), [Weaviate](https://docs.weaviate.io/)
