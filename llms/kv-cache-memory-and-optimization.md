# Transformer KV Cache: Memory and Optimization

## What is cached?
During autoregressive decoding, each new token attends to earlier tokens. A KV cache stores each layer's keys and values so earlier tokens do not need to be recomputed at every decoding step.

Approximate memory:
\[
M\approx 2 L B T H_{kv} D_h \cdot bytes
\]
where L is layers, B batch size, T cached tokens, Hkv KV heads and Dh head dimension. The factor 2 represents keys and values; actual use includes allocator overhead and temporary buffers.

## Optimization options
- Grouped-query or multi-query attention reduces the number of KV heads.
- Sliding-window attention retains only a recent context when supported by the architecture.
- Quantized KV caches trade precision for memory.
- Prefix sharing can reuse common prompt computation when supported by the serving engine.
- Paged allocation reduces fragmentation under variable request lengths.

## Practical reasoning
Long prompts increase prefill work and cache footprint; concurrency multiplies cache demand. Estimate cache use before selecting context limits and concurrent request targets. Leave room for model weights and activations.

## Pitfalls
Cache state is tied to model weights, attention configuration and positions. Eviction changes available context. Quantization must be evaluated for quality and latency. Prefix reuse must respect tenant and authorization boundaries.

## References
- Hugging Face KV cache: https://huggingface.co/docs/transformers/kv_cache
- vLLM: https://docs.vllm.ai/
