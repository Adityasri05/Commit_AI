# Numerical Stability: Softmax and Log-Sum-Exp

Floating-point arithmetic has a finite range. A mathematically correct expression can overflow or underflow when evaluated naively.

## Stable softmax

For logits z, softmax is exp(z_i) / sum(exp(z_j)). Subtract the largest logit m before exponentiating:

    p_i = exp(z_i - m) / sum_j exp(z_j - m), where m = max(z)

The common factor cancels, and every exponent is at most one.

~~~python
import numpy as np

def softmax(logits):
    x = np.asarray(logits, dtype=np.float64)
    e = np.exp(x - np.max(x, axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

print(softmax([1000.0, 1001.0, 999.0]))
~~~

For log probabilities, use log-sum-exp: m + log(sum(exp(x-m))). Framework functions such as PyTorch log_softmax and cross-entropy implement stable formulations.

## Checks and pitfalls

- Test extreme positive and negative logits.
- Probabilities should be finite, non-negative and sum to one within tolerance.
- Do not apply softmax before a loss that expects raw logits.
- Mixed-precision training makes stable reductions especially important.
- Arbitrary clipping changes the function being optimized.

References: [SciPy logsumexp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.logsumexp.html), [PyTorch log_softmax](https://pytorch.org/docs/stable/generated/torch.nn.functional.log_softmax.html)
