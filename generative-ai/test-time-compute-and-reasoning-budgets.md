# Test-Time Compute and Reasoning Budgets

## Concept
Test-time compute is the inference-time computation spent producing an answer. Some language-model tasks benefit from allocating more computation to difficult questions through multiple candidates, search, verification, or iterative refinement.

More tokens or more samples do not automatically mean better reasoning. The system needs a strategy for spending a bounded budget.

## Common strategies
- **Best-of-N sampling:** generate several candidates and select using a verifier or reward model.
- **Search:** explore multiple partial solution paths, as in tree search.
- **Self-consistency:** sample independent reasoning traces and aggregate final answers. This is useful only when answer aggregation is meaningful.
- **Verifier-guided refinement:** generate, check against explicit criteria, and revise.
- **Adaptive allocation:** spend additional compute when confidence or verifier evidence indicates uncertainty.

## Budget design
Define limits before inference:
- maximum generated tokens;
- maximum model calls or candidates;
- wall-clock deadline;
- maximum verifier calls;
- monetary or GPU budget.

Track quality against latency and cost, not quality alone. A simple experiment compares one-pass inference with N-candidate selection on the same held-out task set.

## Evaluation protocol
1. Freeze prompts, model version and decoding settings.
2. Use a representative benchmark with answer-level correctness labels.
3. Record accuracy, tokens, calls, p50/p95 latency and cost per solved task.
4. Report the full quality-cost curve for multiple budgets.
5. Include a no-extra-compute baseline.

## Pitfalls
- Selecting candidates with a weak verifier can amplify errors.
- Correlated samples provide less diversity than independent samples.
- Majority voting can fail when correct answers are rare or outputs are not canonicalized.
- Benchmarks may reward verbose traces rather than actual correctness.
- Budget increases can hide inefficient prompts or retrieval.

## Further reading
- Snell et al., *Scaling LLM Test-Time Compute Optimally*: https://arxiv.org/abs/2408.03314
- Wang et al., *Self-Consistency Improves Chain of Thought Reasoning*: https://arxiv.org/abs/2203.11171

**Practice:** Compare one answer, 5-sample self-consistency, and verifier-selected candidates. Plot accuracy against total tokens and latency.