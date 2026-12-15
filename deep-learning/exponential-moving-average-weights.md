# Exponential Moving Average Weights

## Core idea

EMA maintains a smoothed parameter copy: m_t=beta*m_(t-1)+(1-beta)*theta_t. Larger beta smooths more but lags behind fast changes.

## How it works

Update the EMA copy without gradients after optimizer steps. Decide explicitly how to handle buffers such as batch-normalization statistics; warm-up decay can avoid excessive smoothing early in training.

## Practical workflow

Evaluate raw and EMA checkpoints on the same validation set. Store decay, update frequency, buffer policy and model version with the artifact.

## Pitfalls and further reading

Do not average counters or incompatible buffers. EMA differs from SWA and prediction ensembling. https://pytorch.org/docs/stable/optim.html#weight-averaging-swa-and-ema

When turning this note into an experiment, record library versions, dataset provenance, random seeds and the evaluation protocol. Prefer held-out or prospective evidence over training-set anecdotes.
