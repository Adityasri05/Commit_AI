# Meta Context Engineering and Skill Evolution

Context engineering shapes the instructions, memory, examples, tools, and intermediate artifacts an agent receives at inference time. A static prompt may work for one task family but fail as tasks and environments change.

## Two interacting levels

- **Task level:** an agent executes a task using a context, skills, and tools.
- **Meta level:** a separate process reviews traces and evaluations, then proposes changes to reusable skills or context-building procedures.

The meta process should not blindly rewrite its own instructions after one success. Candidate changes need controlled evaluation.

## A disciplined improvement loop

1. Define a stable task suite and success criteria.
2. Version the current skill and context artifacts.
3. Run a baseline and save complete traces.
4. Identify recurring failure patterns.
5. Propose a small, reviewable change.
6. Evaluate on known tasks and held-out tasks.
7. Promote only if quality improves without violating safety or cost constraints.
8. Keep rollback capability and provenance.

## Avoiding overfitting

Repeatedly optimizing against the same examples can create brittle prompts. Maintain development, validation, and hidden test tasks. Include adversarial and out-of-distribution cases. Compare multiple seeds where execution is stochastic.

## Metrics

Task success, tool correctness, recovery rate, human intervention, token cost, latency, and policy violations. A change that improves success but doubles cost should be reported as a trade-off.

## Reference

Ye et al., *Meta Context Engineering via Agentic Skill Evolution*, ICML 2026: https://proceedings.mlr.press/v306/ye26g.html

**Takeaway:** Treat context improvements like software releases: version, test, review, and preserve rollback.