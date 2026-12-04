# Model Release Checklists and Rollback Evidence

## A model release is a controlled change
Production behavior depends on preprocessing, feature definitions, thresholds, dependencies, prompts, retrieval indexes and serving configuration—not only model weights.

## Release manifest
Record immutable identifiers for:
- model artifact and source commit;
- training dataset snapshot and feature schema;
- preprocessing and postprocessing code;
- evaluation dataset and metric results;
- runtime image and dependency lockfile;
- prompt or policy version for LLM applications;
- configuration, threshold and retrieval-index version.

Do not rely on a mutable tag such as latest as the only record.

## Promotion gates
1. Validate artifact integrity and loadability.
2. Run unit, integration and contract tests.
3. Check offline metrics and subgroup performance against agreed thresholds.
4. Verify latency, memory and cost under representative load.
5. Confirm security, privacy and authorization checks.
6. Deploy to a small traffic slice or shadow environment.
7. Compare live guardrails and document the promotion decision.

## Rollback readiness
Keep the previous known-good artifact and compatible runtime available. Define rollback triggers, authorized operators, expected restore time, schema constraints and how to revert prompts, feature transforms and indexes together.

A model rollback may fail if the new feature schema has become mandatory. Prefer backward-compatible changes and explicit migration plans.

## Evidence to retain
Store the release manifest, test report, approval, deployment timestamp, traffic allocation, monitoring snapshot and rollback result. Avoid storing raw sensitive payloads when aggregate evidence is sufficient.

## Pitfalls
- Comparing metrics from different datasets or label windows.
- Rolling back only model weights while leaving incompatible preprocessing.
- Aggregate metrics hiding subgroup regressions.
- Treating successful deployment as proof of model quality.
- Failing to rehearse rollback before an incident.

## Further reading
- MLflow Model Registry: https://mlflow.org/docs/latest/model-registry.html
- Google Cloud MLOps continuous delivery: https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning

**Practice:** Create a release manifest for a scikit-learn model and write a rollback runbook that restores model, preprocessing and threshold as one versioned unit.