# LLM Inference Quantization: GPTQ, AWQ, and GGUF

Large language models store billions of numerical weights. Quantization represents some of those values with fewer bits, reducing model memory and often improving inference efficiency on compatible hardware.

Quantization is not a single algorithm. It describes a family of techniques with different calibration methods, formats, kernels, and hardware trade-offs.

## Core concepts

- **Full precision:** FP32 or BF16/FP16 weights provide a high-precision baseline.
- **Weight-only quantization:** weights use fewer bits while activations may remain in a higher precision.
- **Weight-and-activation quantization:** both weights and activations are quantized; this can enable efficient integer kernels but may require more careful calibration.
- **Post-training quantization (PTQ):** quantize a trained model without updating all model weights through a new training run.
- **Quantization-aware training (QAT):** simulate quantization effects during training so the model can adapt to them.

For low-bit weights, implementations commonly use scales and sometimes zero-points per tensor, channel, or group. Group size and quantization scheme affect both accuracy and runtime.

## GPTQ, AWQ, and GGUF

### GPTQ

GPTQ is a post-training weight-quantization method that uses approximate second-order information to reduce quantization error as weights are quantized. Implementations commonly use calibration samples and group-wise low-bit weight representations.

### AWQ

Activation-aware Weight Quantization uses activation statistics to identify and protect salient weights or channels during weight-only quantization. It is designed to retain quality with low-bit weights and efficient inference kernels.

### GGUF

GGUF is a model file format used by the llama.cpp ecosystem. It can store model metadata and tensors in multiple quantized representations, including several quantization families. **GGUF is a container format, not one quantization algorithm.** Runtime support and performance depend on the specific quantization type and hardware backend.

These options are not directly interchangeable. Check model architecture support, available kernels, conversion path, and target runtime before choosing.

## A practical selection workflow

1. Save a full-precision or BF16 baseline and record its exact model revision.
2. Select a representative calibration set that resembles real prompts without leaking evaluation answers.
3. Quantize using a supported method and record bit width, group size, calibration settings, and software versions.
4. Verify that the model loads and produces valid outputs in the intended runtime.
5. Compare quality on task-specific evaluation sets, not just a single perplexity number.
6. Measure peak memory, time to first token, inter-token latency, throughput, and concurrency.
7. Test long prompts, structured outputs, multilingual inputs, and safety-sensitive cases.
8. Keep the baseline available for rollback.

## Why fewer bits do not always mean faster inference

A smaller file can reduce memory pressure, but speed depends on the hardware's supported kernels, dequantization overhead, memory bandwidth, batch size, and context length. A quantized model can be slower than a higher-precision model if the runtime lacks an efficient kernel.

## Common pitfalls

- Treating all 4-bit formats as equivalent.
- Comparing different model revisions or tokenizers.
- Using a calibration set that does not represent production prompts.
- Reporting only model file size and ignoring runtime memory.
- Assuming CPU and GPU runtimes support the same quantization kernels.
- Ignoring quality regressions on rare languages, long contexts, or structured tasks.

## Practice

Quantize a small open model with one supported weight-only method. Compare it with the original model on a fixed prompt set. Record file size, peak RAM/VRAM, load time, time to first token, tokens per second, and task quality.

## References

- [GPTQ paper](https://arxiv.org/abs/2210.17323)
- [AWQ paper](https://arxiv.org/abs/2306.00978)
- [llama.cpp documentation](https://github.com/ggml-org/llama.cpp)
- [Hugging Face Transformers quantization](https://huggingface.co/docs/transformers/main/en/quantization/overview)

**Key takeaway:** Quantization trades numerical precision for memory and compute efficiency. Choose a method based on the model, runtime, hardware, and measured task quality—not bit width alone.
