# Attention Mechanisms from Scratch

## Intuition
Attention lets a representation retrieve information from other positions based on learned compatibility. In sequence models, each token can construct a query and compare it with keys from other tokens; the resulting weights combine value vectors.

## Scaled dot-product attention
Given query Q, key K and value V:

```
Attention(Q,K,V) = softmax(Q Kᵀ / sqrt(d_k)) V
```

The scale sqrt(d_k) keeps dot-product magnitudes from growing too large as key dimension increases, which helps avoid saturated softmax distributions.

## Minimal PyTorch implementation
```python
import math
import torch

def scaled_dot_product_attention(q, k, v, mask=None):
    scores = q @ k.transpose(-2, -1) / math.sqrt(q.size(-1))
    if mask is not None:
        scores = scores.masked_fill(~mask, float("-inf"))
    weights = scores.softmax(dim=-1)
    return weights @ v, weights
```

Expected shapes commonly look like [batch, heads, sequence, head_dim]. A broadcastable mask must be designed carefully; a causal mask prevents a position from attending to future tokens.

## Important variants
- **Self-attention:** Q, K and V come from the same sequence.
- **Cross-attention:** queries come from one sequence and keys/values from another, as in encoder-decoder models.
- **Causal attention:** blocks future positions for autoregressive generation.
- **Multi-head attention:** learns several attention subspaces in parallel, then concatenates and projects their outputs.

## Complexity
For sequence length n and hidden width d, dense attention has roughly O(n²d) compute and O(n²) attention-score memory. This quadratic sequence-length cost motivates sparse, local, and IO-aware attention algorithms.

## Debugging checklist
- Check tensor shapes and mask polarity.
- Ensure padded tokens cannot receive attention.
- Check that every query row has at least one allowed key; an all-masked row can produce NaNs.
- Inspect attention weights for shape and numerical finiteness, but do not treat a heatmap as a complete explanation of model behavior.

## Pitfalls
- Forgetting the 1/sqrt(d_k) scale.
- Applying a causal mask with the wrong diagonal convention.
- Confusing attention weights with feature importance.
- Using a boolean mask whose True/False meaning differs from the API.

## Further reading
- Vaswani et al., *Attention Is All You Need*: https://arxiv.org/abs/1706.03762
- PyTorch scaled dot product attention: https://pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention.html

**Practice:** Implement causal and non-causal attention and verify that changing future tokens does not alter earlier causal outputs.