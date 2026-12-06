# U-Net for Image Segmentation

U-Net is an encoder-decoder convolutional architecture designed for pixel-level prediction. Its defining feature is skip connections that transfer spatial detail from encoder stages to matching decoder stages.

## Architecture

1. **Encoder:** repeated convolutions and downsampling capture increasingly large context.
2. **Bottleneck:** deepest representation combines semantic information.
3. **Decoder:** upsampling restores spatial resolution.
4. **Skip connections:** concatenate (or add) encoder features at matching resolutions, helping recover boundaries.
5. **Output head:** a 1×1 convolution produces class logits per pixel.

For binary segmentation, use one logit channel with sigmoid at inference. For mutually exclusive classes, use (C) logits and softmax. During training, pass raw logits to a numerically stable loss such as BCEWithLogitsLoss or CrossEntropyLoss.

## PyTorch shape sketch

```python
import torch
import torch.nn as nn

class DoubleConv(nn.Module):
    def __init__(self, in_ch, out_ch):
        super().__init__()
        self.net = nn.Sequential(
            nn.Conv2d(in_ch, out_ch, 3, padding=1, bias=False),
            nn.BatchNorm2d(out_ch), nn.ReLU(inplace=True),
            nn.Conv2d(out_ch, out_ch, 3, padding=1, bias=False),
            nn.BatchNorm2d(out_ch), nn.ReLU(inplace=True),
        )
    def forward(self, x): return self.net(x)

# A full U-Net pairs encoder feature maps with decoder maps of
# the same spatial size, cropping/padding when dimensions require it.
```

## Losses and metrics

- Cross-entropy handles mutually exclusive pixel classes.
- Dice loss helps when foreground pixels are rare.
- BCE + Dice is common for binary masks.
- Report per-class IoU/Dice; pixel accuracy alone can look excellent when background dominates.

## Data and training checklist

- Apply identical geometric transforms to image and mask.
- Use nearest-neighbor interpolation for categorical masks.
- Split by patient, scene, or source entity—not random neighboring image patches.
- Inspect overlays, boundaries and small objects, not just scalar metrics.

## Pitfalls

Skip connections do not automatically solve class imbalance or annotation noise. Large images may require tiling; blend overlapping tile predictions to reduce seams. Batch normalization can be unstable with tiny batches, so consider GroupNorm.

## References

- Ronneberger et al., [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597).
- [PyTorch segmentation tutorial](https://pytorch.org/tutorials/).