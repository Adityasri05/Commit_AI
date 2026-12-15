# Model Lineage and Provenance in MLOps

Lineage records how an artifact was produced: immutable data snapshots, transformations, source code, dependencies, configuration, training run and evaluation evidence. Provenance supports audits, reproduction and precise rollback.

## Capture

- Dataset and feature snapshot identifiers
- Source commit, container digest and dependency lockfile
- Hyperparameters, seeds, hardware and runtime details
- Training run ID, metrics and evaluation dataset version
- Artifact checksum, registry version and deployment event

Mutable tags such as `latest` are not sufficient identifiers. A manifest should link each artifact to immutable inputs and its evaluation evidence.

## Release controls

Validate manifest completeness and checksums before promotion. Preserve lineage from staging to production. Roll back to the exact prior artifact and configuration, rather than attempting an approximate rebuild.

## Reproducibility caveat

Traceability answers what produced an artifact. Bitwise reproducibility may still be affected by nondeterministic kernels, external data and hardware. Record these limitations explicitly.

Further reading: [MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/) · [SLSA provenance](https://slsa.dev/provenance/)
