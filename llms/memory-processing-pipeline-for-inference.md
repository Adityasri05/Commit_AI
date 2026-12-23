# Memory Processing Pipeline for LLM Inference

Long-context LLM systems often prepare, score, retrieve, and apply external memory before generation. Treating these as separate stages makes performance bottlenecks easier to understand.

## Four stages

1. **Prepare memory:** parse, segment, embed, summarize, or otherwise transform source material.
2. **Compute relevancy:** score candidate memories against the current query or context.
3. **Retrieve:** select a bounded set under token, latency, and diversity constraints.
4. **Apply to inference:** format the selected evidence and pass it to the model with provenance.

The stages have different computational profiles. Preparation may be batch-heavy; relevance scoring and retrieval can be memory- or index-bound; applying memory increases prompt length and prefill work.

## Design questions

- Is memory prepared offline, online, or incrementally?
- How are stale or contradictory memories invalidated?
- Is relevance lexical, dense, learned, or hybrid?
- How are token budgets allocated across evidence sources?
- Can retrieved items be traced back to their original records?
- What is the fallback when retrieval is empty or slow?

## Profiling checklist

Instrument each stage separately. Record queue time, compute time, bytes read, candidate count, selected token count, cache hit rate, and end-to-end time. Measure both p50 and p95 latency under realistic concurrency.

## Optimization ideas

- Precompute stable representations.
- Batch compatible embedding and scoring requests.
- Cache query-independent preparation.
- Avoid moving large memory payloads between services unnecessarily.
- Bound candidate pools before expensive reranking.
- Preserve provenance so compressed or transformed memories remain auditable.

## Pitfalls

A high retrieval score does not guarantee useful context. Excessive memory can increase prefill latency and distract the model. A stale cache can be worse than a slower fresh lookup.

## Reference

He et al., *Understand and Accelerate Memory Processing Pipeline for Large Language Model Inference*, ICML 2026: https://proceedings.mlr.press/v306/he26ab.html

**Takeaway:** Profile memory preparation, relevance, retrieval, and inference application independently before optimizing the whole LLM system.