# Quantization-Aware Training and Deployment Trade-offs

Quantization represents model weights and/or activations with lower-precision numbers. It can reduce memory bandwidth, model size, and inference cost, but may introduce numerical error.

## Post-training quantization vs QAT

- **Post-training quantization (PTQ):** Convert a trained model after training, often using a small representative calibration set.
- **Quantization-aware training (QAT):** Simulate quantization effects during training so the model can adapt to them.

QAT is useful when PTQ causes unacceptable quality loss and retraining or fine-tuning is feasible.

## Quantization intuition

A simple affine quantizer maps a floating-point value x to an integer q using scale s and zero point z:

q = clip(round(x / s) + z, q_min, q_max)

Dequantization approximately reverses the mapping: x_hat = s(q - z). Real frameworks support per-tensor or per-channel scales, symmetric or asymmetric ranges, and different integer formats.

## QAT workflow

1. Establish a full-precision baseline and deployment benchmark.
2. Select supported operators and target hardware.
3. Insert fake-quantization modules during training.
4. Fine-tune with representative data.
5. Convert the trained graph to the target quantized representation.
6. Validate numerical accuracy and runtime on the actual device.

## What to measure

- Task quality and calibration.
- Model artifact size and peak memory.
- Batch-1 latency and throughput at realistic batch sizes.
- Operator fallback to floating point.
- Energy or cost where measurable.

A nominal INT8 model may not run faster if the target hardware lacks efficient kernels or graph conversion introduces unsupported operations.

## Common pitfalls

- Using an unrepresentative calibration dataset.
- Ignoring activation outliers.
- Assuming every layer should use the same precision.
- Comparing latency across different runtimes or warm-up conditions.
- Forgetting preprocessing and output layers in end-to-end measurements.

## Practice

Quantize a small classifier with PTQ, then apply QAT if quality drops. Compare both against FP32 on CPU and record accuracy, size, and latency.

## References

- [PyTorch quantization documentation](https://pytorch.org/docs/stable/quantization.html)
- [TensorFlow Model Optimization](https://www.tensorflow.org/model_optimization)

**Key takeaway:** Quantization is hardware- and workload-dependent. Validate the converted model on the device and runtime that will serve it.
