# End-to-End Benchmarking for RAG Pipelines

A production Retrieval-Augmented Generation system is a pipeline, not a single vector search call. Its quality and cost depend on ingestion, indexing, retrieval, iterative reasoning, generation, and serving infrastructure.

## Benchmark the full lifecycle

Separate at least two workloads:

1. **Ingestion:** parse documents, chunk, embed, and build or update the index.
2. **Query answering:** retrieve evidence, possibly repeat retrieval across hops, generate an answer, and return citations.

A query-only benchmark over a prebuilt index hides ingestion cost and index freshness.

## Useful measurements

| Stage | Example measurements |
|---|---|
| Parsing and chunking | documents/sec, parse failures, token counts |
| Embedding and indexing | vectors/sec, index build time, storage |
| Retrieval | Recall@k, nDCG@k, latency |
| Multi-hop reasoning | evidence coverage, hops, stop accuracy |
| Answer generation | answer correctness, faithfulness, citation support |
| Serving | p50/p95 latency, throughput, cost/query |

Report both stage-level and end-to-end metrics. A fast retriever can still produce a slow pipeline if it triggers too many generation calls.

## Experimental design

- Fix corpus, query set, relevance judgments, model versions, and hardware.
- Include warm and cold cache runs.
- Measure index build and incremental update costs.
- Vary concurrency and query complexity.
- Report quality alongside latency and resource use.
- Keep an untouched test set to avoid tuning to benchmark questions.

## Common mistakes

- Comparing systems with different corpora or chunking policies.
- Reporting only retrieval recall while ignoring answer correctness.
- Omitting ingestion and index storage costs.
- Measuring average latency while hiding tail latency.
- Counting a citation as correct without checking that it supports the claim.

## Reference

MLCommons introduced an end-to-end RAG inference benchmark in August 2026, covering vector database construction and iterative multi-hop question answering: https://mlcommons.org/2026/08/endtoend-inference/

**Takeaway:** Benchmark the complete RAG lifecycle and expose stage-level bottlenecks; no single retrieval score describes production quality.