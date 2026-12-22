# KV Caching and Paged Attention in LLM Serving

Autoregressive language models generate one token at a time. At each step, attention needs keys and values from previous tokens. Recomputing them for the full prefix is wasteful, so inference engines cache them.

## Key-value cache

For each transformer layer, the engine stores attention keys and values for prior tokens. The next token reuses these tensors and computes only the new token's projections. This avoids repeated prefix computation, but cache memory grows with sequence length, layers, hidden dimensions, dtype, and concurrent requests.

## Paged attention intuition

A contiguous cache allocation can waste memory when sequences have different lengths or finish at different times. Paged attention stores KV blocks in fixed-size pages and uses a block table to map logical token positions to physical memory blocks. This improves allocation flexibility and can reduce fragmentation; it does not remove the underlying memory cost.

## Serving implications

- Continuous batching can admit and retire sequences dynamically.
- Prefix caching can reuse KV state for shared prompt prefixes when safe.
- Cache eviction and admission policies affect latency and throughput.
- Multi-query and grouped-query attention reduce KV heads and cache size.
- Model or adapter changes can invalidate cached state.

## Operational metrics

Track time to first token, inter-token latency, tokens per second, active sequences, cache utilization, allocation failures, and prompt-length distribution. Benchmark with realistic concurrency, not only one short prompt.

## Common pitfalls

- Assuming a larger cache always improves throughput.
- Ignoring tenant isolation when reusing prefixes.
- Comparing engines without matching context length and concurrency.
- Treating cache memory as constant independent of request length.

## Practice

Estimate KV memory from layer count, KV-head count, head dimension, dtype bytes, and cached token count. Vary concurrency and context length to identify the memory bottleneck.

## References

- [vLLM documentation](https://docs.vllm.ai/)
- [PagedAttention paper](https://arxiv.org/abs/2309.06180)

**Key takeaway:** KV caching trades memory for decoding efficiency; paged allocation helps manage that memory under variable-length, concurrent workloads.
