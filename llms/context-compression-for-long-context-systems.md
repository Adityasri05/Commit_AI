# Context Compression for Long-Context LLM Systems

Context compression reduces the tokens passed to a language model while trying to preserve information needed for the task. It differs from merely truncating the oldest messages: compression should retain evidence, constraints, entities, and unresolved decisions that affect the next response.

## Common strategies

- **Extractive compression:** keep selected original sentences or passages.
- **Abstractive summaries:** rewrite history into a shorter representation.
- **Structured state:** maintain fields such as goals, decisions, open questions, and source references.
- **Query-aware compression:** retain information relevant to the current request.
- **Hierarchical memory:** summarize older sessions while keeping recent turns verbatim.

## A safe pipeline

1. Define the task and what information must survive.
2. Identify facts, provenance, timestamps, and uncertainty.
3. Compress into a structured record with source pointers.
4. Check that names, numbers, negations, and constraints were preserved.
5. Retrieve original passages when a high-stakes claim needs verification.
6. Measure token reduction and downstream task quality.

## Evaluation

Build a test set of conversations with questions whose answers depend on early, middle, and late turns. Compare the original context with compressed variants using answer accuracy, constraint retention, citation support, token count, and latency. Include adversarial examples with similar entities and conflicting updates.

## Failure modes

- Summaries can silently turn uncertain statements into facts.
- Negations and exceptions are easy to lose.
- Over-compression can merge different people or projects.
- A summary without provenance makes verification difficult.
- Compression optimized for one query can discard details needed by a later query.

## Practical rule

Treat compressed context as a lossy cache, not an authoritative database. Store source identifiers and retrieve the original evidence when needed.

## Further reading

- *Lost in the Middle: How Language Models Use Long Contexts*: https://arxiv.org/abs/2307.03172
- *MemGPT: Towards LLMs as Operating Systems*: https://arxiv.org/abs/2310.08560

**Takeaway:** Good context compression is measured by task-relevant information retained, not just the percentage of tokens removed.