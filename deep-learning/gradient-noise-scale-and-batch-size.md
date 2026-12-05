# Gradient Noise Scale and Batch Size Selection

Mini-batch gradients are noisy estimates of the full-dataset gradient. Batch size controls a trade-off among gradient variance, hardware utilization, memory, and optimization behavior.

## 1. Gradient estimate

For per-example gradients \(g_i=\nabla_\theta\ell_i(\theta)\), a batch of size \(B\) estimates:

\[
\hat g_B=\frac{1}{B}\sum_{i=1}^{B}g_i.
\]

Under independent sampling, the variance of the mean generally decreases approximately as \(1/B\). Real training data and sampling schemes can violate the simplifying assumptions.

## 2. Gradient noise scale

Informally, the gradient noise scale compares stochastic-gradient variance with the squared magnitude of the mean gradient. A common trace-based intuition is:

\[
\mathcal{S}\propto\frac{\operatorname{tr}(\operatorname{Cov}[g])}{\|\mathbb{E}[g]\|^2}.
\]

Large noise relative to signal means more examples may be useful for a stable direction. The quantity changes during training and depends on model, data, loss, and optimizer.

## 3. Choosing a batch size

- Start with the largest batch that fits comfortably, not necessarily the largest possible.
- Measure examples/second, accelerator utilization, memory, and time-to-target-quality.
- Increase batch size only if it improves throughput or optimization.
- Revisit learning rate and warmup when changing batch size.
- Compare equal compute budgets as well as equal epoch counts.

## 4. Gradient accumulation

When memory limits the physical batch, accumulate gradients over microbatches:

```python
optimizer.zero_grad()
for x, y in microbatches:
    loss = criterion(model(x), y) / len(microbatches)
    loss.backward()
optimizer.step()
```

This approximates a larger batch for many standard losses. BatchNorm statistics, stochastic layers, variable token counts, and distributed reduction details can make it differ from one physical large batch.

## 5. Common mistakes

- Assuming a larger batch always improves generalization or speed.
- Forgetting to scale the loss during accumulation.
- Comparing runs with different numbers of optimizer updates.
- Ignoring data-loader bottlenecks and communication overhead.

## References

- McCandlish et al., *An Empirical Model of Large-Batch Training* (2018): https://arxiv.org/abs/1812.06162
- PyTorch performance tuning: https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html

**Exercise:** benchmark batch sizes 32, 64, and 128; report throughput, peak memory, and validation quality at a fixed wall-clock budget.
