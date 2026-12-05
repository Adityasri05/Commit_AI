# Retraining Triggers and Data Readiness Checks

A model should not be retrained merely because a calendar says so. Retraining is a controlled production change that needs evidence, suitable data, evaluation, and rollback.

## Trigger categories
- **Scheduled:** periodic refresh for predictable change.
- **Data drift:** input distribution changes; a signal to investigate, not proof of quality loss.
- **Concept drift:** relationship between inputs and target changes; often requires delayed labels.
- **Performance degradation:** task metrics cross a predefined threshold.
- **Business change:** policy or population changes invalidate old assumptions.

## Data readiness gate
Before training, verify schema/type compatibility, freshness, completeness, label availability and delay, duplicate/leakage checks, subgroup coverage, lineage, permissions, and time boundaries. A large dataset is not useful if labels are wrong or recent examples leak into evaluation.

## Safe workflow
1. Create an immutable dataset snapshot.
2. Record code, configuration, feature, and dependency versions.
3. Train a candidate without replacing production.
4. Compare with the current champion using a fixed protocol.
5. Run safety, fairness, calibration, and latency gates relevant to the use case.
6. Shadow or canary the candidate where appropriate.
7. Promote with auditable approval and rollback.

## Avoiding retraining loops
Drift may be caused by seasonality, logging changes, or a broken upstream pipeline. Add minimum sample sizes, persistence windows, alert deduplication, and investigation before training begins.

Track trigger frequency, data-ready pass rate, training cost, candidate win rate, time from alert to decision, rollback rate, and post-deployment performance.

## References
- Google Cloud MLOps architecture: https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
- NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework

**Practice:** write a retraining policy for a weekly demand model, including exact triggers, label delay, readiness checks, and rollback criteria.
