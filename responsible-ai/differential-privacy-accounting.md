# Differential Privacy Composition and Privacy Accounting

Differential privacy (DP) limits how much the output of a computation can reveal about any one individual's data. A guarantee is commonly expressed using ε (epsilon) and δ (delta).

A mechanism is (ε, δ)-DP if, for neighboring datasets D and D' differing in one individual's contribution, every output event S satisfies:

    P[M(D) ∈ S] ≤ exp(ε) P[M(D') ∈ S] + δ

The neighboring-dataset definition is part of the threat model.

## Why composition matters

A training pipeline may access data repeatedly through gradient steps, hyperparameter trials, evaluations, and repeated releases. Privacy loss accumulates. A single-step guarantee is not the guarantee for the entire pipeline.

Basic sequential composition bounds a sequence of (εᵢ, δᵢ)-DP mechanisms by (Σ εᵢ, Σ δᵢ)-DP. This can be loose. Rényi Differential Privacy (RDP) and privacy-loss-distribution accountants can provide tighter estimates under their assumptions.

## DP-SGD intuition

Differentially private SGD typically:
1. Computes per-example gradients.
2. Clips each gradient to a maximum norm C.
3. Aggregates clipped gradients.
4. Adds calibrated random noise.
5. Updates model parameters.

Clipping bounds one example's influence; noise provides the privacy mechanism. Sampling scheme, batch size, number of steps, noise multiplier, and adjacency definition all affect accounting.

## Practical accounting checklist

- Define add/remove-one or replace-one adjacency.
- State record-level, user-level, or organization-level privacy.
- Record sampling method and rate.
- Record clipping norm, noise multiplier, batch size, and optimizer steps.
- Use a vetted accountant compatible with the algorithm.
- Include hyperparameter search and repeated releases where applicable.
- Report ε together with δ, dataset size, and assumptions.
- Store accountant configuration and software version with the experiment.

## Common pitfalls

- Reporting only the noise multiplier as if it were epsilon.
- Ignoring privacy loss across training steps.
- Confusing record-level with user-level privacy.
- Releasing many model checkpoints without accounting for them.
- Assuming DP protects data outside the defined neighboring relation.
- Choosing δ without considering dataset size and threat model.

## Practice

Use a vetted DP-SGD library and accountant on a small classification dataset. Compare privacy budgets as training steps and noise multiplier change. Do not implement production privacy accounting from scratch.

## References

- Dwork and Roth, *The Algorithmic Foundations of Differential Privacy*: https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf
- [Opacus documentation](https://opacus.ai/)
- [TensorFlow Privacy](https://github.com/tensorflow/privacy)

**Key takeaway:** Differential privacy is an end-to-end accounting claim. Count relevant accesses and releases, state the adjacency model, and report the accountant's assumptions.