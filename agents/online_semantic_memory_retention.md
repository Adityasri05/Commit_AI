# Online Semantic Retention for Long-Horizon Agents

Long-running agents accumulate observations, decisions, tool results, and preferences. The active context window is finite, so an agent must decide what to retain before knowing exactly which future task will arrive. This is a memory-selection problem under a budget, not simply a text-summarization problem.

## Why recency is insufficient

A recent detail may be irrelevant, while an older constraint may remain essential. A short memory can also omit relationships, provenance, or conditions that make a fact safe to use.

A memory item should carry content and stable ID, source and timestamp, confidence or verification status, scope, expiry policy, and dependencies on other items.

## Retention as constrained selection

Let M be candidate memories, b_i their token costs, and B the context budget. A simplified objective is:

`maximise U(S) subject to Σ(i in S) b_i ≤ B`

Here U(S) estimates future task utility. Items can be complementary: a decision may be useful only when its assumptions are retained. Selecting each item independently by score can lose important relationships. Sensitivity and deletion rules should be hard constraints, not merely low utility scores.

## Practical retention pipeline

1. Extract candidate facts from interactions.
2. Attach provenance, scope, confidence, and sensitivity labels.
3. Resolve contradictions without silently overwriting sources.
4. Identify dependencies and group related items.
5. Estimate utility under the token budget.
6. Select a compact set while preserving required constraints.
7. Re-evaluate after new evidence or user correction.
8. Propagate deletion and expiry to derived summaries and indexes.

## Evaluation

Use held-out future tasks. Compare FIFO, recency, embedding similarity, frequency-based, and learned retention policies at equal token budgets. Measure downstream success, retrieval accuracy, unsupported-memory use, contradiction rate, token cost, deletion compliance, and latency. Evaluate across multiple horizons and task types.

## Example

A project memory contains the chosen database, a rejected alternative, the reason for rejection, and a security constraint. Keeping only “database = PostgreSQL” may be insufficient if future work needs to know why an extension was rejected or which data must never be stored. Retain the decision with its rationale and scope when its expected future value justifies the cost.

## Common pitfalls

- Treating summaries as ground truth rather than derived artifacts.
- Keeping sensitive details because they score highly for relevance.
- Losing negation, dates, or conditions during compression.
- Allowing contradictory memories to coexist without status labels.
- Evaluating retrieval similarity instead of downstream usefulness.

## Practice

Create a synthetic conversation history and future questions. Implement a token-budgeted baseline using embeddings plus provenance filters. Compare it with recency-only selection and inspect failures where a dependency or constraint was dropped.

## Further reading

- [Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts](https://arxiv.org/)
- [LongBench](https://github.com/THUDM/LongBench)
- [LoCoMo benchmark](https://snap-research.github.io/locomo/)

**Key takeaway:** Good agent memory preserves future usefulness, provenance, constraints, and deletion semantics—not merely the shortest summary.