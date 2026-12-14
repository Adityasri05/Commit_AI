# Sharpness-Aware Minimization (SAM)

## Motivation

Two parameter settings can have similar training loss but different local loss geometry. A solution whose loss rises sharply under small parameter perturbations may be more sensitive to noise or distribution changes than one in a flatter region.

SAM seeks parameters with low worst-case loss in a small neighborhood:

\[
\min_w \max_{\|\epsilon\|_2\leq\rho} L(w+\epsilon)
\]

Here \(\rho\) controls the neighborhood radius. SAM is an optimization procedure, not a guarantee that a model will generalize better on every dataset.

## Two-step update

A practical approximation performs two gradient evaluations:

1. Compute \(g=\nabla_w L(w)\).
2. Perturb parameters in the normalized gradient direction: \(\epsilon=\rho g/(\|g\|_2+\delta)\).
3. Compute the loss gradient at \(w+\epsilon\).
4. Restore original parameters and update using the second gradient.

The first gradient estimates a direction toward a nearby high-loss point; the second gradient updates the original weights.

## PyTorch-style training sketch

```python
# Illustrative pseudocode: optimizer.zero_grad(), backward(), and
# optimizer.step() are standard PyTorch operations.
loss = criterion(model(inputs), targets)
loss.backward()
grad_norm = torch.norm(torch.stack([
    p.grad.norm(2) for p in model.parameters()
    if p.grad is not None
]))
with torch.no_grad():
    for p in model.parameters():
        if p.grad is not None:
            p.add_(p.grad * (rho / (grad_norm + 1e-12)))

optimizer.zero_grad(set_to_none=True)
criterion(model(inputs), targets).backward()

with torch.no_grad():
    for p in model.parameters():
        if p.grad is not None:
            p.sub_(p.grad * (rho / (grad_norm + 1e-12)))
optimizer.step()
```

This sketch is incomplete for production: save the original perturbation per parameter and restore it exactly before the optimizer step. The example shows the two-pass idea, not a drop-in optimizer implementation.

## Practical considerations

- SAM approximately doubles forward/backward compute for each update.
- Batch normalization statistics and stochastic layers need careful handling across the two passes.
- Mixed precision requires correct gradient scaling and unscaling before computing the global norm.
- Compare equal compute budgets, not merely equal epoch counts.
- Tune \(\rho\) with validation data; too large a neighborhood can destabilize training.

## Experiment

Train the same architecture with SGD and SAM using matched data order and compute budgets. Track training/validation loss, accuracy, wall-clock time, and sensitivity to small weight perturbations. Repeat with several seeds.

## References

- [Foret et al. (2021), Sharpness-Aware Minimization](https://arxiv.org/abs/2010.01412)
- [Official SAM reference implementation](https://github.com/google-research/sam)
