# Context Packing and Position Bias in RAG

Retrieval-Augmented Generation systems often retrieve more relevant passages than can fit into the model's context budget. Selecting, ordering, and compressing those passages is called context packing.

A good retriever can still produce a weak answer if the final context is redundant, poorly ordered, or places decisive evidence where the model is less likely to use it.

## The context budget

A request may need to reserve tokens for system instructions, the user question and conversation history, retrieved evidence, tool descriptions or output schemas, and the model's answer plus a safety margin.

Do not fill the entire advertised context window. Tokenization, provider limits, hidden formatting, and output reservation can reduce usable input capacity.

## Position bias and the lost-in-the-middle effect

Long-context models may use information differently depending on where it appears. Some experiments find that relevant evidence near the beginning or end of a long prompt is used more reliably than evidence buried in the middle.

This behavior varies by model, task, prompt, and context length. Measure it for the target application rather than treating it as a universal rule.

## A practical packing pipeline

1. Retrieve candidates with source IDs and relevance signals.
2. Remove exact and near-duplicate passages.
3. Apply authorization filters before content is sent to the model.
4. Group related passages by document, section, or time.
5. Preserve titles, headings, and enough neighboring context.
6. Select passages under a token budget.
7. Order evidence using a tested strategy.
8. Include source identifiers for attribution.
9. Reserve output tokens and validate final prompt length.

## Selection strategies

### Relevance-first

Sort by retrieval or reranker score. This is a simple baseline, but can place similar passages together and omit complementary evidence.

### Diversity-aware selection

Penalize redundant passages while retaining relevance. Maximal Marginal Relevance (MMR) is one approach:

    MMR(d) = lambda * relevance(d)
             - (1 - lambda) * max_similarity(d, selected)

A high lambda favors relevance; a lower value favors diversity. Similarity and score normalization affect the result.

### Parent or neighborhood expansion

Retrieve a precise child chunk, then add a limited parent section or neighboring context. This can restore definitions and qualifications without including an entire document.

### Query-focused compression

Summarize or extract only evidence relevant to the question. Compression can remove important qualifiers, so retain source spans and evaluate factual preservation.

## Ordering experiments

Possible strategies include relevance order, chronological order, source-grouped order, strongest evidence near the beginning and a concise synthesis near the end, or placing key evidence near the question.

No ordering strategy is universally best. Compare them with the same query set and model version.

## Evaluation

Create questions that require evidence from different positions and multiple sources. Measure answer correctness and groundedness, citation precision and recall, whether each required fact was used, performance as evidence moves through context, prompt tokens, latency, and cost.

A useful stress test permutes passage order while preserving the same evidence. Large performance changes reveal position sensitivity.

## Common pitfalls

- Packing passages only by similarity score.
- Filling context with duplicate chunks.
- Removing headings or qualifiers during compression.
- Mixing evidence from different document versions.
- Including unauthorized content before applying access filters.
- Assuming a larger context window guarantees better reasoning.

## Practice

Use a fixed set of questions and retrieved passages. Compare relevance-first, diversity-aware, and source-grouped packing. Then permute evidence positions and measure answer and citation quality.

## References

- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [LangChain: Contextual compression](https://python.langchain.com/docs/how_to/contextual_compression/)
- [LlamaIndex documentation](https://docs.llamaindex.ai/)

**Key takeaway:** Retrieval chooses candidate evidence; context packing determines what the model actually sees and where it sees it. Evaluate the complete prompt, not just the top-k list.