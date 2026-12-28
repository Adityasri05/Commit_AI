# Executable Benchmark Generation for AI Agents

An agent benchmark is useful only when its tasks, environment, and grader measure the capability we care about. Manually writing every task is expensive; generating tasks from plain-language requirements can improve coverage, but only if the generated benchmark is independently validated.

## Benchmark construction pipeline

1. **Specify a capability:** e.g. modify a repository while preserving existing behavior.
2. **Create a task contract:** initial state, user request, permitted tools, expected final state, and forbidden side effects.
3. **Build a deterministic fixture:** use a small repository, database, or simulated service with a known starting snapshot.
4. **Generate candidate tasks:** vary requirements, constraints, and environment state without changing the capability being tested.
5. **Write hidden tests:** assert observable outcomes rather than matching one implementation.
6. **Review validity:** ensure tasks are solvable, unambiguous, and not leaking their answer through filenames or hints.
7. **Freeze a versioned split:** keep development tasks separate from a held-out evaluation set.

## Example task contract

```yaml
id: add-pagination
initial_state: fixtures/catalog-v1
request: "Add cursor pagination to the product endpoint."
must_hold:
  - existing filters still work
  - cursor is stable for equal sort keys
  - invalid cursors return a client error
must_not:
  - expose internal database identifiers
grader: tests/test_pagination.py
```

The contract is illustrative; a real harness should validate this schema and pin fixture and grader versions.

## Grader design

Prefer multiple independent checks:
- **Functional:** expected behavior is present.
- **Regression:** previously supported behavior still works.
- **Safety:** prohibited actions did not occur.
- **Efficiency:** tool calls, latency, or token budgets stayed within limits.

Do not grade by exact patch text. Two correct implementations may differ substantially.

## Validity checks

- Run tasks against a reference implementation to detect impossible tasks.
- Run trivial baselines to detect tasks solvable without the target capability.
- Mutate requirements to test whether the grader catches missing constraints.
- Have a human inspect a sample for ambiguity and hidden assumptions.
- Track pass rates by skill and task family, not only one aggregate score.

## Common failure modes

- Generated tasks accidentally duplicate templates from training data.
- Public tests reveal the hidden acceptance criteria.
- A grader rewards a shortcut that violates the user's intent.
- Benchmark generation and grading share the same faulty assumption.
- Scores rise because tasks get easier, not because agents improve.

## Practical exercise

Build five small repository-maintenance tasks. For each, save a clean starting commit, write hidden tests before running an agent, and compare a simple scripted baseline with an agent. Manually inspect every disagreement.

## References

- [SWE-bench](https://www.swebench.com/)
- [Inspect AI evaluation framework](https://inspect.aisi.org.uk/)
- [3DGameAgentBench paper roundup (Dec 2026)](https://openbeat.io/papers)

**Key takeaway:** Generated benchmarks need independent fixtures, hidden tests, validity checks, and versioned held-out tasks. More tasks do not automatically mean better measurement.
