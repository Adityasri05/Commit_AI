# PagedAttention and Continuous Batching for LLM Serving

Autoregressive language models repeatedly read previously generated tokens through the key-value (KV) cache. In production, the cache can consume substantial GPU memory, and requests have different prompt lengths and generation lengths. Efficient serving must manage both memory and scheduling.

PagedAttention and continuous batching are techniques used by modern LLM inference systems to improve utilization under variable workloads.

## Why the KV cache is expensive

For each transformer layer, the server stores keys and values for tokens already processed. A rough memory estimate is:

    KV bytes ~= 2 * layers * tokens * kv_heads * head_dim * bytes_per_value

The factor 2 represents keys and values. Actual memory also depends on tensor layout, cache dtype, parallelism, and runtime implementation.

Long prompts, long generations, many concurrent requests, and large batch sizes all increase KV-cache demand.

## PagedAttention intuition

A conventional allocator may reserve large contiguous cache regions for each sequence. Variable sequence lengths can create fragmentation and waste reserved memory.

PagedAttention divides the KV cache into fixed-size blocks. A logical sequence maps its token positions to physical blocks through a block table. Blocks can be allocated as needed and released when a request finishes.

Benefits include less fragmentation from variable sequence lengths, more flexible allocation, better memory utilization under concurrent requests, and support for scheduling more active sequences within a memory budget.

Paging does not make KV memory free. The server still tracks block ownership, sequence state, and cache capacity.

## Continuous batching

Traditional static batching waits for a group of requests and processes them together. If one sequence finishes early, its slot may remain underused until the batch completes.

Continuous batching updates the active batch as requests arrive and finish:
1. Admit a request when capacity is available.
2. Schedule its prompt prefill.
3. Schedule decode steps for active sequences.
4. Remove completed or cancelled sequences.
5. Admit waiting requests into freed capacity.

The scheduler balances prompt prefill, token-by-token decoding, fairness, and tail latency.

## Prefill and decode are different workloads

- Prefill processes the prompt and is often compute-intensive.
- Decode generates one or a small number of tokens per step and is often constrained by memory bandwidth and KV-cache access.

A serving system may optimize these phases differently. Chunked prefill can reduce interference from very long prompts, but scheduling choices affect latency and throughput.

## What to benchmark

Measure time to first token (TTFT), inter-token latency, end-to-end latency and P95/P99, output tokens per second, request throughput, GPU memory utilization, queue wait time and rejection rate, and output correctness.

Test realistic distributions of prompt length, output length, concurrency, and cancellation. A benchmark with identical short prompts can hide production bottlenecks.

## Operational trade-offs

- Larger concurrency may improve throughput but worsen tail latency.
- Aggressive batching may increase waiting time for small requests.
- Prefix caching can save prefill work when prefixes are identical and safe to reuse.
- Cache sharing requires isolation so one request cannot access another request's data.
- Memory pressure can cause preemption, recomputation, or request rejection.

## Practical starting point

Use an inference engine such as vLLM or another runtime that supports continuous batching. Keep model, quantization, hardware, scheduler settings, and workload fixed when comparing configurations.

~~~bash
pip install vllm
vllm serve YOUR_MODEL_ID
~~~

This is a starting point only. Select a model that fits the hardware, configure authentication and network exposure safely, and consult the engine's current documentation for supported options.

## Common pitfalls

- Reporting tokens per second without TTFT or tail latency.
- Ignoring prompt-length and output-length distributions.
- Assuming a paged cache removes all memory limits.
- Comparing different quantization or model settings as if only the scheduler changed.
- Exposing an inference endpoint without authentication or rate limits.
- Reusing cache state across users without safe isolation.

## Practice

Benchmark an LLM server with short, medium, and long prompts at several concurrency levels. Record TTFT, inter-token latency, throughput, and peak memory. Explain where throughput gains begin to hurt latency.

## References

- [PagedAttention paper: Efficient Memory Management for LLM Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [vLLM documentation](https://docs.vllm.ai/)
- [NVIDIA Triton Inference Server](https://github.com/triton-inference-server/server)

**Key takeaway:** Efficient LLM serving is a memory-allocation and scheduling problem as much as a model-compute problem. Measure realistic workloads, not just peak tokens per second.