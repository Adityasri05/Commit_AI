# Membership Inference Auditing for ML Models

A membership inference attack attempts to determine whether a particular record was part of a model's training dataset. It is a privacy risk because model behavior can sometimes reveal information about training membership, especially when the model overfits or exposes rich confidence outputs.

## Threat model

Specify the target record and meaning of membership; the attacker's access (black-box labels, probabilities, logits, or white-box internals); available auxiliary data and attacker knowledge; and how member and non-member candidates are constructed. Results from one threat model do not automatically generalize to another.

## Common attack signals

An attacker may compare confidence, loss, entropy, or output patterns for candidate records. Shadow-model attacks train models on similar data to learn how member and non-member examples behave. Modern audits may use calibrated likelihood-ratio or reference-model approaches.

## Evaluation

Construct balanced member and non-member candidate sets from the same population. Avoid leakage between shadow data and target evaluation. Report attack ROC-AUC, precision/recall at relevant operating points, and advantage over random guessing. Include confidence intervals and subgroup analysis.

A high AUC indicates distinguishability in the tested setting; it is not a direct estimate of how many real users will be exposed.

## Mitigation and governance

- Reduce overfitting with suitable regularization and early stopping.
- Limit unnecessary confidence/logit exposure.
- Use differential privacy where the privacy objective and cost are appropriate.
- Apply access controls and rate limits.
- Document training-data provenance and retention.
- Re-audit after major model, data, or serving changes.

Do not present differential privacy as a guarantee against every privacy threat; it protects a defined neighboring-dataset relation under stated accounting assumptions.

## Practice

Train a deliberately overfit classifier and run a simple confidence-based membership attack. Add regularization and compare attack performance, utility, and calibration. Keep the exercise on a dataset you are authorized to use.

## References

- Shokri et al., [Membership Inference Attacks Against Machine Learning Models](https://arxiv.org/abs/1610.05820)
- [ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter)

**Key takeaway:** Membership inference is an empirical privacy test whose meaning depends on the attacker's access and data assumptions. State the threat model and report more than one metric.
