# Lottery Ticket Hypothesis and Winning Subnetworks

The lottery ticket hypothesis studies whether a randomly initialized dense neural network contains a sparse subnetwork that can train to accuracy comparable to the original network when trained from its original initialization.

A **winning ticket** is not simply any small model produced by pruning. The central claim concerns the combination of a particular sparse mask and the initialization values retained under that mask.

## Iterative magnitude pruning

A common experimental procedure is:

1. Initialize a dense network and save its initial weights.
2. Train the network to a chosen stopping point.
3. Rank eligible weights by absolute magnitude.
4. Prune a fraction of the smallest-magnitude weights.
5. Reset surviving weights to their original initial values.
6. Retrain the masked network and repeat if desired.

The mask is fixed during retraining unless the experiment explicitly studies dynamic sparsity.

## What must be compared?

Use identical data splits, optimizer settings, training budgets, and evaluation metrics. Compare:
- The dense baseline.
- A sparse network trained from its original initialization.
- The same sparse mask trained from a fresh random initialization.
- Optionally, a sparse network trained without resetting weights.

These controls help isolate whether the original initialization matters.

## Practical considerations

- Record the exact mask and random seed.
- Specify whether pruning is global or per-layer.
- Avoid pruning biases or normalization parameters unless intended.
- Report sparsity and accuracy together.
- Measure actual latency and memory: unstructured sparsity does not guarantee faster execution on ordinary hardware.

## Minimal PyTorch-style masking idea

```python
# Conceptual sketch: mask is a tensor of zeros and ones.
with torch.no_grad():
    for parameter, initial, mask in zip(model.parameters(),
                                        initial_parameters,
                                        masks):
        parameter.copy_(initial * mask)
```

A production experiment must ensure optimizer state is reset consistently when comparing initialization-reset conditions.

## Pitfalls

A sparse parameter count is not the same as hardware acceleration. Sparse kernels and compatible hardware are needed for speedups. Also, results can depend on architecture, dataset, training schedule, and pruning method; do not present the hypothesis as a universal law.

## Exercise

On a small MNIST MLP, compare dense training with iterative magnitude pruning at several sparsity levels. Plot test accuracy against sparsity and report inference latency separately.

## Further reading

- Frankle and Carbin, *The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks* (ICLR 2019).