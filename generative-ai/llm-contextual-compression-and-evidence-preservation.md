# Contextual Compression with Evidence Preservation

RAG systems may retrieve more text than the model can use. Contextual compression reduces irrelevant material while preserving evidence, qualifiers and provenance.

## Approaches

- Extractive filtering keeps relevant original spans.
- Structured extraction converts passages into fields with source offsets.
- Query-focused summaries condense evidence but retain source links.
- Redundancy removal collapses repeated facts across overlapping chunks.

## Safe pipeline

1. Retrieve a broad candidate set.
2. Compress each candidate with query-aware logic.
3. Preserve document ID, page/section and original offsets.
4. Verify each compressed claim maps to source evidence.
5. Fit final context to a token budget.
6. Cite original sources, not generated summaries.

## Evaluate

Measure evidence recall before and after compression, answer correctness, citation precision, token reduction, latency and cost. Include questions about exceptions, units, time ranges and multi-hop evidence.

## Pitfalls

Abstractive summaries can introduce unsupported claims. Compression can remove negation or table headers. A fluent summary is not a citation. Enforce tenant permissions during compression and keep an auditable source path.

References: [LlamaIndex postprocessors](https://docs.llamaindex.ai/), [Ragas](https://docs.ragas.io/)
