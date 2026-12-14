# Stochastic Depth and Drop Path

## Core idea

Dropout randomly masks activations. Stochastic depth instead skips an entire residual branch during training. For a residual block

\[
y=x+F(x)
\]

a stochastic-depth version is

\[
y=x+\frac{m}{q}F(x),\quad m\sim Bernoulli(q)
\]

where \(q\) is the probability that the branch is kept. Inverted scaling by \(1/q\) keeps the branch's expected contribution approximately unchanged during training. At inference, the full network is used without random dropping.

**Drop path** is commonly used for a similar per-example residual-branch mask, especially in vision architectures. Terminology and exact masking granularity vary by implementation.

## Why it can help

Skipping residual branches acts as structured regularization and exposes the model to shallower subnetworks during training. It can reduce overfitting and improve optimization in very deep residual architectures. It is not equivalent to permanently pruning layers.

## Implementation sketch

```python
import torch

def drop_path(branch, keep_prob, training):
    if not training or keep_prob == 1.0:
        return branch
    if not 0.0 < keep_prob <= 1.0:
        raise ValueError("keep_prob must be in (0, 1]")
    shape = (branch.shape[0],) + (1,) * (branch.ndim - 1)
    mask = branch.new_empty(shape).bernoulli_(keep_prob)
    return branch * mask / keep_prob

# In a residual block:
# output = shortcut(x) + drop_path(residual_branch(x), q, self.training)
```

The mask above is shared across non-batch dimensions, so each example keeps or drops the whole branch. Per-token or per-channel variants have different semantics.

## Scheduling

A common strategy increases drop probability with depth: early blocks are retained more often, while later blocks are dropped more frequently. The schedule should be explicit and reported with the model configuration.

## Pitfalls

- Applying random dropping during evaluation makes predictions stochastic.
- Forgetting expectation-preserving scaling changes activation magnitudes.
- Using a mask shape that drops individual pixels accidentally changes the method.
- Aggressive drop rates can underfit or destabilize small models.
- Compare against dropout, weight decay, and data augmentation under controlled compute.

## Practice

Add drop path to a small residual CNN. Compare constant and depth-dependent schedules, reporting validation accuracy and run-to-run variance across multiple seeds.

## References

- [Huang et al. (2016), Deep Networks with Stochastic Depth](https://arxiv.org/abs/1603.09382)
- [timm DropPath implementation](https://github.com/huggingface/pytorch-image-models)
