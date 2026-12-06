# Shadow Evaluation for ML Model Releases

Shadow deployment sends a copy of production traffic to a candidate while the current model remains authoritative. Candidate outputs are logged and evaluated without controlling user responses.

## Workflow
1. Validate and version the candidate artifact.
2. Duplicate eligible requests asynchronously or via controlled fan-out.
3. Keep the current model authoritative.
4. Apply privacy and access controls to copied payloads.
5. Compare latency, errors, resource use and output differences.
6. Join delayed labels to predictions when available.
7. Promote only after predefined gates pass.

## What to compare
Prediction disagreement, score distributions, task metrics when labels arrive, p50/p95/p99 latency, timeouts, resource use and subgroup behavior. For stochastic models, compare distributions unless deterministic settings are appropriate.

## Engineering concerns
Sample or rate-limit shadow traffic to avoid doubling inference cost. Use separate credentials and queues. Candidate failures must not backpressure the primary path. Redact sensitive fields before logging.

## Pitfalls
Shadow success is not proof of correctness when labels are missing. Traffic duplication may violate consent or retention rules. A candidate may look fast under low shadow load but fail at full concurrency.

## Practice
Replay sanitized requests to current and candidate endpoints. Report disagreement, latency percentiles and errors; define promotion thresholds before inspecting results.

## References
- [Google Cloud MLOps architecture](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [Kubernetes networking concepts](https://kubernetes.io/docs/concepts/services-networking/).