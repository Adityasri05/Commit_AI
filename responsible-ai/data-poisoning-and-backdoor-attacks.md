# Data Poisoning and Backdoor Attacks in Machine Learning

Data poisoning occurs when an attacker influences training data or the training pipeline to degrade a model or introduce hidden behavior. A backdoor is a particularly concerning case: a model behaves normally on ordinary inputs but produces an attacker-chosen behavior when a trigger is present.

These risks affect datasets, annotation workflows, pretrained checkpoints, third-party packages, and model update pipelines.

## Threat models

- **Availability or integrity poisoning:** An attacker adds, changes, or deletes training examples so overall quality degrades or selected predictions become wrong.
- **Label flipping:** Labels are changed while inputs remain similar. This can distort decision boundaries, especially when data is limited.
- **Clean-label poisoning:** Examples retain apparently correct labels but are crafted to influence how the model learns. Label review alone may not detect these attacks.
- **Backdoor or trigger attack:** A trigger pattern, phrase, patch, or feature is associated with a target behavior during training. Clean validation accuracy may remain high while trigger inputs fail.
- **Supply-chain compromise:** A dataset, pretrained model, dependency, annotation tool, or artifact store is modified before training.

## Why ordinary validation may miss it

A random validation set drawn from the same compromised dataset can contain the same poisoning pattern or fail to include the trigger. Aggregate accuracy may remain high even when a small targeted trigger causes serious failure.

## Defensive controls

### Data provenance

- Record source, license, collection time, transformations, and pipeline version.
- Keep immutable raw snapshots and checksums.
- Track dataset and label revisions.
- Restrict write access to approved ingestion paths.

### Quality and anomaly review

- Check duplicates, near-duplicates, label conflicts, outliers, and unexpected class patterns.
- Review suspicious clusters and rare trigger-like features.
- Use independent annotation or review for high-impact labels.
- Compare incoming data with trusted historical distributions.

### Training and artifact security

- Pin dependencies and verify downloaded artifacts.
- Isolate training jobs and limit credentials.
- Record code, data, configuration, and checkpoint hashes.
- Authenticate trusted model artifacts where possible.
- Restrict who can approve and promote a model.

### Backdoor assessment

Evaluate clean performance and trigger-sensitive behavior using an authorized, documented test protocol. No single detector reliably finds every backdoor. Trigger searches and activation analyses can be expensive and may produce false positives.

## Incident response

If poisoning is suspected:
1. Freeze affected dataset and model versions.
2. Preserve logs, hashes, and pipeline metadata.
3. Identify the first stage where suspicious data or artifacts appeared.
4. Assess clean and targeted behavior using independent evaluation data.
5. Retrain from a verified source when justified.
6. Rotate compromised credentials and repair ingestion controls.
7. Document residual uncertainty and monitor the replacement model.

Deleting suspicious rows without understanding the source can leave the pipeline vulnerable to reinfection.

## Common pitfalls

- Trusting labels as proof that examples are benign.
- Using only random train/test splits.
- Assuming a clean validation score rules out a backdoor.
- Downloading checkpoints or datasets without provenance checks.
- Applying one detector as a definitive verdict.
- Failing to preserve evidence during an incident.

## Practice

Create a small, clearly labeled toy dataset in a sandbox and compare a clean model with a deliberately poisoned model. Use the exercise only to understand defensive evaluation. Measure clean accuracy and trigger-specific behavior separately, then write a provenance and incident-response checklist.

## References

- [Biggio and Roli: Wild Patterns — Ten Years After the Rise of Adversarial Machine Learning](https://doi.org/10.1109/TCYB.2018.2841600)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [MITRE ATLAS](https://atlas.mitre.org/)

**Key takeaway:** Training data and model artifacts are part of the attack surface. Provenance, access control, independent evaluation, and incident readiness are essential defenses.