# Test-Time Adaptation

Test-time adaptation (TTA) updates a model or its normalization state using information available from incoming, unlabeled test data. It is useful when deployment data differs from training data, but labels are unavailable or delayed.

## The setting

Let a model be trained on source distribution (P_s(x,y)), then deployed on target inputs from (P_t(x)). Standard inference assumes the learned parameters remain fixed. TTA attempts to reduce the mismatch using only permitted test-time signals.

Common approaches include:

- **Normalization adaptation:** update batch-normalization statistics using target batches.
- **Entropy minimization:** adjust selected parameters to make predictions more confident.
- **Self-supervised objectives:** solve an auxiliary task on target examples.
- **Parameter-efficient adaptation:** update a small adapter while freezing the backbone.

## Example workflow

1. Train and validate a classifier on labeled source data.
2. Freeze a clean source checkpoint.
3. Stream target batches without labels.
4. Apply a documented adaptation rule.
5. Evaluate on a separately held-out labeled target set for research measurement only.
6. Compare against the frozen model and a source-only baseline.

## Critical safeguards

- Never use hidden target labels to drive adaptation.
- Define whether test examples arrive independently, in batches, or as a stream.
- Reset or isolate state between evaluation episodes when required.
- Monitor prediction collapse and catastrophic forgetting.
- Keep a frozen fallback model and log every parameter/statistics update.

## Failure modes

Entropy minimization can make a wrong prediction more confident. A batch containing multiple domains can contaminate shared normalization statistics. Online adaptation can also make results order-dependent.

## Metrics

Report target accuracy where labels are available for evaluation, calibration, adaptation compute, latency, and performance before/after adaptation. Include corruption and no-shift cases to detect regressions.

## References

- Wang et al., *Tent: Fully Test-Time Adaptation by Entropy Minimization*: https://arxiv.org/abs/2006.10726
- Nado et al., *Evaluating Prediction-Time Batch Normalization for Robustness under Covariate Shift*: https://arxiv.org/abs/2006.10963

**Takeaway:** TTA is a deployment-time learning procedure. Its data access, state-reset policy, and failure detection must be part of the evaluation protocol.