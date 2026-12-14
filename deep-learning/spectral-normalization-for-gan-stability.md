# Spectral Normalization for GAN Stability

## Why constrain a layer?

The spectral norm of a matrix \(W\) is its largest singular value:

\[
\|W\|_2=\max_{\|x\|_2=1}\|Wx\|_2
\]

It measures the maximum amplification of an input perturbation by a linear layer. Spectral normalization divides the weight by an estimate of this value:

\[
\bar W=\frac{W}{\sigma(W)}
\]

This constrains the layer's largest singular value to approximately one. It is widely used in GAN discriminators to control sensitivity and help stabilize adversarial training.

## Power iteration

Computing a full singular value decomposition at every update is expensive. Power iteration estimates the dominant singular vectors:

1. Initialize unit vectors \(u\) and \(v\).
2. Alternate \(v\leftarrow W^T u/\|W^T u\|\) and \(u\leftarrow Wv/\|Wv\|\).
3. Estimate \(\sigma(W)\approx u^T Wv\).
4. Normalize the weight using this estimate.

The estimate is approximate and quality depends on iteration count and state updates.

## PyTorch usage

```python
import torch.nn as nn
from torch.nn.utils.parametrizations import spectral_norm

discriminator = nn.Sequential(
    spectral_norm(nn.Linear(784, 512)),
    nn.LeakyReLU(0.2),
    spectral_norm(nn.Linear(512, 1)),
)
```

PyTorch manages the parametrization and power-iteration state. For convolutional layers, the weight tensor is reshaped according to the implementation's matrix view; this is not always the exact operator norm of the full convolution.

## Important distinctions

- Spectral normalization is not the same as weight decay: it targets the largest singular value rather than penalizing all weights.
- Constraining individual layers does not automatically prove the whole network is globally 1-Lipschitz, especially with residual paths, normalization, or non-1-Lipschitz operations.
- It does not solve mode collapse by itself.
- Apply it consistently to the intended discriminator layers and monitor training dynamics.

## Practice

Train a small GAN with and without spectral normalization using identical seeds and settings. Compare discriminator gradient norms, generated sample diversity, and stability across multiple runs. Do not judge only by one attractive sample grid.

## References

- [Miyato et al. (2018), Spectral Normalization for GANs](https://arxiv.org/abs/1802.05957)
- [PyTorch spectral_norm parametrization](https://pytorch.org/docs/stable/generated/torch.nn.utils.parametrizations.spectral_norm.html)
