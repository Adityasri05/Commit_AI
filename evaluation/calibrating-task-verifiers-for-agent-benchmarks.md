# Calibrating and Auditing Task Verifiers for Agent Benchmarks

An agent benchmark usually turns an interaction into a verdict: solved or not solved, sometimes with a partial score. The component producing that verdict is a **task verifier**. It may compare a final database state, inspect files, run tests, check a structured answer, or ask a model to judge a result.

A benchmark can have a strong-looking leaderboard and still be misleading if its verifier rejects correct work or accepts incorrect work. Verifier quality is therefore part of benchmark validity, not an implementation detail.

This note focuses on task-level verifiers and their calibration. It complements general LLM-judge auditing: the central question here is whether the benchmark's actual pass/fail mechanism measures task completion reliably.

## 1. Define the target before measuring the verifier

Write down what counts as success independently of the verifier implementation.

For each task, define:

- required postconditions (for example, a row exists with the expected value);
- forbidden side effects (for example, unrelated records must remain unchanged);
- acceptable equivalent outcomes;
- environmental assumptions and permitted tools;
- what evidence is sufficient to establish each condition.

A task may have several postconditions. Decide whether all are required, whether some are optional, and how partial completion is scored. Avoid silently changing the definition after seeing model outputs.

## 2. Build an adjudicated audit set

Sample benchmark attempts and label them using an independent procedure:

1. Include apparent passes, apparent failures, borderline cases, and adversarial attempts.
2. Have reviewers inspect the task specification and authoritative environment state, not only the agent's explanation.
3. Use two reviewers for ambiguous cases and record adjudication disagreements.
4. Keep the verifier output hidden from reviewers during initial labeling where practical.
5. Preserve evidence snapshots so labels can be reproduced.

The audit set should cover task families, environment states, tool paths, and difficulty levels. A random sample estimates average behavior, while deliberate oversampling of rare failure modes helps diagnose them. If cases are oversampled, use appropriate sampling weights when estimating population-level rates.

## 3. Measure errors in both directions

Treat the independent adjudication as the reference label for the audit sample.

| | Adjudicated success | Adjudicated failure |
|---|---:|---:|
| Verifier says pass | True positive (TP) | False positive (FP) |
| Verifier says fail | False negative (FN) | True negative (TN) |

Useful metrics:

- **False-accept rate:** FP / (FP + TN). How often genuinely failed attempts are accepted.
- **False-reject rate:** FN / (FN + TP). How often genuinely successful attempts are rejected.
- **Precision of pass decisions:** TP / (TP + FP). How trustworthy a reported pass is.
- **Recall of successful attempts:** TP / (TP + FN). How many real successes the verifier recognizes.
- **Balanced accuracy:** average of sensitivity and specificity, useful when success and failure prevalence differ.

Always show denominators and counts. If a denominator is zero, report the metric as undefined rather than silently replacing it with zero. Overall accuracy can conceal a verifier that nearly always predicts the majority class.

## 4. Calibrate confidence when the verifier emits a score

Some verifiers return a confidence or continuous score instead of only a binary decision. A score of 0.9 should correspond to roughly 90% success among comparable cases if it is intended as a probability.

Assess this with:

- reliability diagrams (group predictions into bins and compare mean confidence with observed success frequency);
- Brier score for probabilistic binary outcomes;
- log loss, with care around extreme probabilities;
- calibration error summaries, alongside the diagram and bin counts.

A score is not automatically a probability. If a verifier emits an arbitrary similarity score, first define and validate a mapping to success probability on held-out adjudicated data. Do not fit a calibration map and report its performance on the same cases.

For a binary-only verifier, confidence calibration is unavailable. Focus on error rates and threshold behavior instead.

## 5. Choose thresholds according to benchmark risk

If a verifier has a tunable threshold, select it on a development audit set and freeze it before final evaluation. The appropriate threshold depends on the cost of each error:

- False accepts inflate benchmark success and can reward broken behavior.
- False rejects suppress genuine capability and can distort comparisons.
- High-stakes safety tasks may require especially low false-accept rates.
- Exploratory benchmarks may prefer broader recall, but must report the trade-off.

Plot false-accept and false-reject rates across thresholds. Report the selected operating point and why it fits the benchmark's purpose. Never tune the threshold on the hidden test leaderboard.

## 6. Stress-test the verifier

Create controlled pairs where the task's true outcome is known and change one property at a time.

Examples:

- Correct final state with a different but equivalent sequence of actions: verdict should remain pass.
- Correct visible output but an incorrect persisted state: verdict should fail if persistence is required.
- Correct required changes plus an unrelated destructive side effect: verdict should fail when the side effect violates the specification.
- Agent claims success in text but did not perform the operation: verdict should fail.
- Tool returns a success message but the environment state did not change: verdict should fail.
- Harmless formatting or ordering variation: verdict should remain unchanged.

These are metamorphic tests for task verification. They reveal whether the verifier checks the actual postconditions or merely recognizes familiar traces and persuasive explanations.

## 7. Prevent benchmark leakage and verifier gaming

- Keep hidden task instances and expected states separate from public examples.
- Avoid accepting an agent-generated summary as the sole proof of completion.
- Validate persisted state and side effects using trusted environment interfaces.
- Randomize non-semantic identifiers and task details where possible.
- Version verifier code, test fixtures, task specifications, and environment images.
- Re-audit after changing tools, environment versions, or task-generation logic.
- Test whether agents can exploit hard-coded strings, predictable IDs, or incomplete checks.

A verifier should be deterministic where possible. If an LLM is unavoidable, constrain its input to the evidence needed, require structured reasons, and audit its decisions against independent labels.

## 8. Worked calculation

Suppose an audit contains 200 adjudicated attempts:

- 80 are genuine successes and the verifier accepts 72 of them.
- 120 are genuine failures and the verifier incorrectly accepts 12.

Then TP = 72, FN = 8, FP = 12, and TN = 108.

- Pass precision = 72 / (72 + 12) = 85.7%.
- Successful-attempt recall = 72 / 80 = 90%.
- False-accept rate = 12 / 120 = 10%.
- False-reject rate = 8 / 80 = 10%.
- Balanced accuracy = (90% + 90%) / 2 = 90%.

The verifier looks reasonably strong, but one in ten failed attempts is still counted as a benchmark success. Whether that is acceptable depends on the benchmark's purpose and the effect on rankings. Report confidence intervals as well; point estimates from a finite audit sample are uncertain.

## 9. Practical audit workflow

1. Freeze the benchmark and verifier versions.
2. Define success and failure independently of the implementation.
3. Draw a representative audit sample and a separate stress-test set.
4. Obtain independent labels with evidence and adjudication.
5. Compute the confusion matrix and class-wise metrics.
6. Inspect errors by task family, environment, and failure type.
7. Calibrate scores or select a threshold on development data only.
8. Freeze the verifier and evaluate once on held-out audit cases.
9. Publish the audit protocol, counts, uncertainty, limitations, and version hashes.

## Practice exercise

Create a tiny file-management benchmark with tasks to create, rename, and preserve files. Implement a verifier that checks only the final filename, then build an independent audit script that also checks file contents and unintended deletions.

Generate at least 50 correct and 50 faulty attempts, including cases with persuasive success messages but incorrect filesystem state. Calculate the confusion matrix, identify false accepts, and improve the verifier. Keep a held-out set to confirm that the fix generalizes.

## Common mistakes

- Treating the verifier's own output as ground truth.
- Auditing only examples that the verifier already rejects.
- Reporting accuracy without class-wise error rates or denominators.
- Estimating population error from a deliberately oversampled stress set without weights.
- Tuning thresholds on the final benchmark test set.
- Checking agent narration instead of authoritative task state.
- Ignoring correlated errors across tasks that share the same verifier code.
- Publishing a benchmark score without the verifier version and audit limitations.

## References

- [Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks (31 December 2026 research listing)](https://openbeat.io/papers/agents)
- [AgentSuite: Component-Based Benchmark Auditing Pipeline](https://proceedings.mlr.press/v306/suh26a.html)
- [Inspect AI evaluation framework](https://inspect.aisi.org.uk/)
- [Auditing LLM benchmark graders](./auditing-llm-benchmark-graders.md)

**Key takeaway:** An agent benchmark measures the agent and its verifier together. Independently label outcomes, quantify false accepts and false rejects, stress-test the verifier against real task state, and disclose uncertainty before trusting leaderboard scores.
