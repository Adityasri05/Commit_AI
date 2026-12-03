# Membership Inference Risk and Mitigation

Membership inference asks whether a particular record was used to train a model. An attacker may compare confidence scores, loss or behavior to infer membership, potentially revealing sensitive participation.

## Why risk occurs
Overfitting can make predictions on training examples differ from unseen examples. Risk depends on model, dataset and attacker capabilities; small datasets and detailed prediction access can increase exposure.

## Evaluation
Define the attacker and available signals. Use separate member and non-member records without duplicate leakage. Report attack AUC and advantage at relevant false-positive rates. A low score on one attack does not prove privacy.

## Mitigations
- Reduce overfitting with suitable regularization and validation.
- Limit unnecessary confidence/logit exposure; apply access controls and rate limits.
- Consider differential privacy during training when the privacy/utility trade-off is justified.
- Minimize retained training data and restrict internal access.
- Evaluate the deployed interface, not only a local checkpoint.

## Pitfalls
Hiding probabilities is not a formal guarantee. Differential privacy requires correct accounting of sampling, noise and training steps. Do not publish sensitive membership labels or raw examples in reports.

## References
- Shokri et al., Membership Inference Attacks (2017): https://doi.org/10.1109/SP.2017.41
- NIST Privacy Framework: https://www.nist.gov/privacy-framework
