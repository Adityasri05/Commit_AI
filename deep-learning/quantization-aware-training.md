# Quantization-Aware Training

Quantization stores weights and/or activations at lower precision, often reducing model size and improving inference efficiency on supported hardware.

## PTQ versus QAT

- Post-training quantization (PTQ) converts a trained model, often using representative calibration data.
- Quantization-aware training (QAT) simulates quantization noise during fine-tuning so model parameters can adapt.

An affine quantizer maps a value x approximately to round(x / scale) + zero_point, then clips it to the supported integer range. Fake-quantization modules simulate this operation during training; gradients commonly use a straight-through approximation.

## Workflow

1. Train a floating-point baseline.
2. Identify target hardware and supported quantization scheme.
3. Insert observers and fake-quantization modules.
4. Fine-tune on representative data.
5. Convert to the target representation.
6. Benchmark accuracy, size, latency and throughput on target hardware.

## Pitfalls

Calibration data must represent production inputs. Unsupported operators may fall back to slower paths. Weight-only, dynamic and static quantization differ. A smaller checkpoint does not guarantee lower end-to-end latency.

Use current framework documentation because APIs and backend support evolve: [PyTorch quantization](https://pytorch.org/docs/stable/quantization.html).
