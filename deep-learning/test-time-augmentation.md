# Test Time Augmentation

## Core idea

TTA applies label-preserving transforms to an input, predicts each view, maps outputs back to original coordinates and aggregates. Classification often averages probabilities; segmentation and detection require inverse spatial transforms.

## How it works

Test transforms independently, then combine only those that preserve task semantics. For detection, invert resize/flip coordinate transforms before box fusion.

## Practical workflow

Compare single-view and TTA quality, calibration, throughput, latency and memory on a held-out set. Batch views only when resource constraints permit.

## Pitfalls and further reading

Flips can invalidate text or asymmetric classes. Misaligned masks/boxes make aggregation wrong; never tune on the test set. https://doi.org/10.1186/s40537-019-0197-0

When turning this note into an experiment, record library versions, dataset provenance, random seeds and the evaluation protocol. Prefer held-out or prospective evidence over training-set anecdotes.
