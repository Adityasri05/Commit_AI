# Shared Cross-Layer KV Cache Compression

## Why the KV cache matters

Autoregressive transformers reuse keys and values from earlier tokens so they do not recompute the full prefix at every decoding step. For a decoder with batch size B, cached length T, layers L, KV heads H, head dimension d, and element size s bytes, a rough cache footprint is:

`2 × B × T × L × H × d × s`

The factor of two is for keys and values. Long contexts and concurrent requests can therefore exhaust accelerator memory before compute becomes the bottleneck.

## From per-layer caches to shared representations

Ordinary multi-head attention stores a separate key and value tensor for each layer. A cross-layer compression design instead encodes information for multiple layers into a compact shared representation per token, then reconstructs or consumes layer-specific information during attention.

A research direction reported in December 2026 explores extremely compact shared codes and kernels that attend to them directly. Treat reported compression ratios as workload- and architecture-specific research results, not a universal guarantee.

## Design questions

- **What is shared?** Keys, values, latent features, or a learned code?
- **Where is decoding done?** Reconstruct full tensors, or compute attention against compressed codes?
- **What is the error budget?** Measure perplexity and task quality, not only tensor reconstruction error.
- **What is the systems cost?** Include quantization, metadata, memory transfers, kernel launches, and dequantization.
- **What is the workload?** Prefill and decode have different compute and memory profiles.

## A useful memory estimate

For a model with 32 layers, 8 KV heads, head dimension 128, bf16 cache, batch 1 and 16,384 cached tokens:

`2 × 1 × 16384 × 32 × 8 × 128 × 2 bytes = 2 GiB`

This is a simplified estimate; actual implementations may use grouped-query attention, padding, allocator overhead, and different cache layouts.

## Evaluation plan

1. Fix model weights, tokenizer, prompts, and decoding settings.
2. Compare baseline cache, quantized cache, and compressed shared cache.
3. Measure peak allocated memory and maximum concurrent sequences.
4. Record prefill throughput, decode tokens/second, and p50/p95 latency.
5. Evaluate perplexity plus long-context retrieval and reasoning tasks.
6. Test multiple context lengths and batch sizes; report quality-memory trade-offs.

## Common mistakes

- Comparing memory at different batch sizes or context lengths.
- Reporting compression ratio without end-to-end latency.
- Ignoring numerical error accumulation across many decoding steps.
- Assuming a custom attention kernel is portable across GPU architectures.
- Treating a paper's single-model result as production evidence.

## Practical exercise

Implement a small cache-footprint calculator using the formula above. Then vary context length, KV-head count, precision, and batch size. Explain which variable gives the largest reduction without changing model weights.

## References

- [FlashAttention: Fast and Memory-Efficient Exact Attention](https://arxiv.org/abs/2205.14135)
- [PagedAttention / vLLM](https://arxiv.org/abs/2309.06180)
- [Hugging Face cache strategies](https://huggingface.co/docs/transformers/kv_cache)

**Key takeaway:** KV-cache optimization is a systems trade-off among memory, bandwidth, latency, and model quality. Always benchmark the complete serving workload.