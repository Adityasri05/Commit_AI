# Stochastic Weight Averaging

## Core idea

SWA averages later model checkpoints: theta_SWA=(1/K)sum(theta_k). It is parameter averaging, not prediction ensembling, and can improve generalization when checkpoints occupy a compatible region of parameter space.

## How it works

Use a suitable late-training learning-rate schedule, update an AveragedModel at selected epochs, and recompute batch-normalization statistics with PyTorch update_bn when applicable.

## Practical workflow

Compare SWA with the final checkpoint on identical held-out data and across seeds. Record checkpoint cadence and learning-rate schedule.

## Pitfalls and further reading

Do not average unrelated runs or ignore buffers. SWA is not guaranteed to help. https://arxiv.org/abs/1803.05407

When turning this note into an experiment, record library versions, dataset provenance, random seeds and the evaluation protocol. Prefer held-out or prospective evidence over training-set anecdotes.
