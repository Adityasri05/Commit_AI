# Canary Rollouts for Machine Learning Services

A canary rollout sends a small portion of production traffic to a new model or serving version before wider release. It reduces blast radius and provides evidence from real workloads, but only when traffic assignment and rollback criteria are designed carefully.

## Rollout stages

1. Validate the artifact and configuration offline.
2. Deploy the candidate to an isolated serving pool.
3. Run smoke tests and shadow traffic where appropriate.
4. Route a small, representative traffic percentage to the canary.
5. Compare service health and model-quality signals.
6. Increase traffic in controlled steps.
7. Promote fully or roll back.

Shadow traffic evaluates a candidate without using its response for the user's decision. Canary traffic serves candidate responses to a subset of users.

## What to monitor

**Service signals:** error rate, timeout rate, p50/p95/p99 latency, CPU/GPU and memory, queue depth, and saturation.

**Model signals:** prediction distributions, confidence, abstention rate, drift, safety-policy outcomes, and delayed ground-truth quality when labels arrive.

Segment by important cohorts. An aggregate metric can hide a regression for a small but high-impact user group.

## Experiment design

Use stable assignment so a user does not randomly switch versions between requests when consistency matters. Ensure the canary receives representative traffic and enough observations. Define minimum sample sizes and rollback thresholds before launch.

## Rollback readiness

Keep the previous artifact, configuration, and schema compatibility available. Roll back automatically for clear service-health violations, but use human review for ambiguous quality signals. A rollback should not depend on rebuilding the old model.

## Common pitfalls

- Comparing different traffic mixes.
- Promoting based on too few examples.
- Monitoring latency but ignoring quality and safety.
- Changing model, prompt, and feature schema simultaneously.
- Failing to test rollback itself.

## Practice

Simulate a 5% canary for a classifier API. Inject a latency regression and a subgroup accuracy regression. Define which signals trigger automatic rollback and which require further investigation.

## References

- [Google Cloud canary deployment guidance](https://cloud.google.com/deploy/docs/deployment-strategies/canary)
- [Kubernetes deployment strategies](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

**Key takeaway:** A canary is a controlled experiment in production. Predefine success and rollback criteria, compare like with like, and keep the previous version ready.
