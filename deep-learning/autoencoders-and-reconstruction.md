# Autoencoders and Reconstruction Learning

## What an autoencoder learns
An autoencoder maps an input x to a latent representation z with an encoder, then reconstructs x̂ with a decoder:

```
z = encoder(x)
x_hat = decoder(z)
L = reconstruction_loss(x, x_hat)
```

The bottleneck or other constraints encourage the model to capture useful structure instead of simply copying the input.

## Main variants
- **Undercomplete:** latent dimension is smaller than input dimension.
- **Denoising:** reconstruct clean x from a corrupted input.
- **Sparse:** penalize latent activations to encourage sparse codes.
- **Variational autoencoder (VAE):** learn a distribution over latent variables with a reconstruction term and KL regularization. A VAE is a probabilistic generative model, not merely a deterministic compressor.

## PyTorch starter
```python
import torch
from torch import nn

class Autoencoder(nn.Module):
    def __init__(self, input_dim=784, latent_dim=32):
        super().__init__()
        self.encoder = nn.Sequential(nn.Linear(input_dim, 128), nn.ReLU(),
                                     nn.Linear(128, latent_dim))
        self.decoder = nn.Sequential(nn.Linear(latent_dim, 128), nn.ReLU(),
                                     nn.Linear(128, input_dim), nn.Sigmoid())

    def forward(self, x):
        z = self.encoder(x.flatten(1))
        return self.decoder(z).view_as(x)
```

For inputs scaled to [0,1], binary cross-entropy may be appropriate; mean squared error is another common choice. Match the loss to the output distribution and activation.

## Applications
- Compression and representation learning.
- Denoising images or signals.
- Anomaly detection when normal examples reconstruct better than unusual ones.
- Pretraining when labels are scarce.

## Anomaly detection caveat
Choose a threshold using a validation set that reflects expected deployment conditions. A powerful autoencoder may also reconstruct anomalies well, so reconstruction error is not a universal anomaly score.

## Evaluation and pitfalls
- Compare against simple baselines such as PCA.
- Inspect reconstructions, not only aggregate loss.
- Prevent train/test leakage when fitting normalization.
- Do not infer semantic quality solely from low pixel-wise error.
- For a VAE, monitor reconstruction and KL terms separately; posterior collapse can make latent variables unused.

## Further reading
- Hinton & Salakhutdinov, *Reducing the Dimensionality of Data with Neural Networks*: https://doi.org/10.1126/science.1127647
- Kingma & Welling, *Auto-Encoding Variational Bayes*: https://arxiv.org/abs/1312.6114

**Practice:** Train a denoising autoencoder on MNIST and compare noisy inputs, reconstructions, and latent-space embeddings.