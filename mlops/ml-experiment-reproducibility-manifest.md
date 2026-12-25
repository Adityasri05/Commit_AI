# Reproducible Machine Learning Experiment Manifests

A model score is difficult to trust or reproduce if the exact data, code, environment, and training configuration are unknown. An experiment manifest records inputs needed to identify a run and investigate differences.

## What to record
- Source-code commit and dirty-working-tree status.
- Dataset version, immutable location, and preprocessing version.
- Train, validation, and test split identifiers or random seed.
- Model architecture and initialization.
- Hyperparameters, optimizer, scheduler, and stopping rule.
- Python, framework, CUDA, driver, and dependency versions.
- Hardware and distributed-training configuration.
- Evaluation dataset, metric definitions, and artifact checksums.
- Run start time and completion status.

Do not store secrets, private raw records, or credentials in the manifest.

## Example YAML manifest
```yaml
experiment:
  name: customer-churn-baseline
  code_commit: "a1b2c3d"
  seed: 42
data:
  dataset_version: "churn-v3"
  split_version: "split-2026-12"
model:
  family: xgboost
  parameters:
    max_depth: 6
    learning_rate: 0.05
training:
  early_stopping_rounds: 30
environment:
  python: "3.12"
  framework: "xgboost-2.x"
evaluation:
  dataset: "validation-v3"
  metric: "roc_auc"
```

Values are illustrative; record exact resolved versions from the actual run.

## Reproducibility levels
- Traceability: identify what ran and which artifacts it produced.
- Repeatability: rerun in the same environment and obtain sufficiently similar results.
- Reproducibility: obtain consistent results in an independently recreated environment within stated tolerances.

GPU kernels, parallel reductions, nondeterministic operations, and distributed scheduling can prevent bit-for-bit equality. Document tolerances instead of promising exact identity.

## Practical workflow
1. Generate the manifest at run start.
2. Capture code commit and resolved configuration.
3. Record dataset and artifact hashes.
4. Log metrics and environment details with the run.
5. Store the manifest beside model artifacts.
6. Test a clean rerun from the manifest.
7. Compare outputs and explain differences.

## Pitfalls
- Recording only a random seed while ignoring data and dependency versions.
- Using mutable dataset names such as latest.
- Saving a config that differs from the resolved runtime config.
- Omitting preprocessing code or feature definitions.
- Assuming deterministic flags guarantee identical results on all hardware.

## Practice
Run the same small scikit-learn experiment twice from a manifest. Compare split IDs, package versions, metrics, and serialized artifact hashes. Then change one dependency and record the difference.

## References
- [MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/)
- [DVC experiment management](https://dvc.org/doc/user-guide/experiment-management)
- [PyTorch reproducibility notes](https://pytorch.org/docs/stable/notes/randomness.html)

**Key takeaway:** A reproducible experiment is a traceable package of code, data, configuration, environment, and evaluation—not just a saved model file.