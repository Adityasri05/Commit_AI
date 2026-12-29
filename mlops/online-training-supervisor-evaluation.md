# Evaluating Online ML Training Supervisors

Most training recipes are selected before a run begins. Real training jobs can change regime mid-run: loss spikes, gradient norms explode, labels become skewed, validation performance plateaus, or data pipelines stall. An online training supervisor observes telemetry and recommends bounded interventions.

## Separate observation from intervention

A supervisor may monitor:
- training and validation loss;
- gradient norm and update-to-weight ratio;
- learning rate and optimizer state;
- throughput, memory, and data-loader wait time;
- class or slice metrics;
- checkpoint health and numerical failures.

Possible actions include pausing, lowering the learning rate, increasing diagnostics, rolling back to a checkpoint, or requesting human review. Every action should have explicit preconditions, limits, and rollback behavior.

## Why evaluation is difficult

A supervisor can appear successful by intervening frequently, using future information, or exploiting a benchmark's known failure patterns. Evaluate the complete policy against fixed baselines and held-out training scenarios.

## Experimental design

1. Create reproducible training scenarios with controlled faults and regime shifts.
2. Split scenarios by dataset, model family, and fault type into development and held-out sets.
3. Compare no-supervisor, static-rule, and learned-supervisor baselines.
4. Give every method the same compute and wall-clock budget.
5. Record the full event timeline, proposed action, applied action, and resulting metrics.
6. Repeat with multiple random seeds.

## Metrics

- **Time to detection:** delay between fault onset and alert.
- **Recovery rate:** fraction of recoverable runs restored to a healthy state.
- **False intervention rate:** unnecessary changes on healthy runs.
- **Time-to-quality:** wall-clock time to reach a predefined validation target.
- **Compute overhead:** extra GPU/CPU time spent monitoring.
- **Regret:** quality or cost difference from an appropriate oracle or fixed baseline.
- **Safety violations:** actions outside configured bounds.

Report distributions and confidence intervals, not only the best run.

## Guardrails

- Never let a supervisor modify its own evaluation labels.
- Require minimum evidence before high-impact interventions.
- Keep hard resource and learning-rate bounds outside the model.
- Preserve checkpoints and optimizer state before risky changes.
- Make actions auditable and replayable.
- Use a human approval gate for destructive or costly operations.

## Practice exercise

Train a small classifier while injecting a controlled learning-rate instability and a data-label shift. Compare a fixed threshold alert with a rule-based supervisor. Measure detection delay, false alarms, recovery, final accuracy, and compute overhead.

## References

- [PyTorch Profiler](https://pytorch.org/docs/stable/profiler.html)
- [MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

**Key takeaway:** a training supervisor must be evaluated as a decision policy over time, including intervention costs and safety—not merely by final model accuracy.
