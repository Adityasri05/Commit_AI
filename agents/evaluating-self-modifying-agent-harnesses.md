# Evaluating Self-Modifying Agent Harnesses

## What is an agent harness?

A harness is the software surrounding a model that controls context construction, tool access, planning loops, retries, feedback, memory, and verification. Changing the harness can change task performance even when model weights remain frozen.

A self-modifying agent proposes changes to its own instructions, tools, routing, or control logic based on previous task trajectories. This creates a risk familiar from machine learning: optimizing against visible training tasks can overfit.

## The evaluation problem

Suppose an agent repeatedly edits its harness until it performs well on 50 development tasks. A higher score on those same tasks does not establish general improvement. The agent may memorize task-specific patterns, add brittle special cases, or exploit weaknesses in the evaluator.

Use a task-level split:
- **Development tasks:** available for diagnosing failures and proposing changes.
- **Validation tasks:** used for selecting candidate harness versions.
- **Held-out tasks:** inaccessible during revisions and used once for final generalization measurement.

Split by task family or environment where possible, not merely by paraphrased prompt, to reduce leakage.

## A controlled protocol

1. Freeze the base model, tool versions, environment, and evaluator.
2. Save a baseline harness and configuration hash.
3. Run development tasks and preserve complete trajectories.
4. Let the revision process propose one identifiable change at a time.
5. Evaluate candidates on development and validation suites.
6. Accept revisions only under a predeclared rule, such as improved validation success without safety or cost regressions.
7. After the revision budget is exhausted, evaluate the selected version on held-out tasks.
8. Repeat with multiple seeds and report uncertainty.

## Metrics beyond task success

- Task success and partial-credit score.
- Regression rate on previously passing tasks.
- Tool-call count, token use, and wall-clock cost.
- Unsafe or unauthorized action rate.
- Recovery rate after tool errors.
- Performance by task family and difficulty.
- Number of revisions needed to obtain a gain.

## Common failure modes

- Changing model, prompt, tools, and evaluator simultaneously.
- Using the same tasks for revision and final reporting.
- Accepting a higher average score despite safety regressions.
- Ignoring task-family variance and reporting one aggregate.
- Failing to preserve exact harness versions and traces.

## Practical exercise

Create a tiny benchmark of 20 deterministic coding or tool-use tasks. Use 12 for development, 4 for validation, and 4 held out. Compare a baseline harness with one retry-policy change. Report success, regression count, tool calls, and cost.

## References

- [SWE-bench](https://www.swebench.com/)
- [AgentBench](https://arxiv.org/abs/2308.03688)
- [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)

**Key takeaway:** A self-improving harness needs the same discipline as a learning algorithm: controlled revisions, versioning, and genuinely unseen evaluation tasks.