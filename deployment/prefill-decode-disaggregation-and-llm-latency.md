# LLM Prefill/Decode Disaggregation and Latency

## Two different phases of generation

Autoregressive LLM serving has two computational phases:

- **Prefill:** process the input prompt in parallel across its tokens and build the key-value (KV) cache.
- **Decode:** generate output tokens autoregressively, typically one step at a time, reusing the KV cache.

Prefill is often compute-intensive and benefits from parallelism. Decode is frequently memory-bandwidth- and latency-sensitive because each step reads model weights and cached activations.

## Latency metrics

- **Time to First Token (TTFT):** time from request acceptance to the first generated token. Prompt length and queueing can strongly affect it.
- **Time per Output Token (TPOT):** average time between generated tokens after the first.
- **End-to-end latency:** includes queueing, prefill, decode, network, and serialization.
- **Throughput:** tokens or requests completed per unit time.

Always define whether measurements include queueing and warm-up. A low average can hide poor p95/p99 latency.

## Disaggregated serving

In a disaggregated architecture, prefill and decode workers may run on separate pools of accelerators. The prefill worker computes the prompt KV cache and transfers it to a decode worker.

Potential benefits:
- allocate compute resources according to different phase demands;
- isolate prompt-heavy traffic from long-generation traffic;
- improve utilization when workloads have uneven prompt/output lengths.

Costs and constraints:
- KV cache transfer consumes network bandwidth and can add latency;
- scheduling and routing become more complex;
- cache placement, fault recovery, and backpressure need explicit design;
- a phase split may hurt small workloads where transfer overhead exceeds the benefit.

## How to evaluate

Use a representative request distribution, not one fixed prompt. Vary prompt length, output length, concurrency, and arrival rate. Report TTFT and TPOT percentiles, throughput, accelerator utilization, KV transfer bytes, queue wait, and cost per generated token.

Compare a colocated baseline with disaggregated serving under equal hardware budgets. Include cold starts and overload tests.

## Common pitfalls

- Optimizing tokens/second while ignoring TTFT.
- Comparing systems with different batching or sampling settings.
- Ignoring KV transfer and network contention.
- Reporting only mean latency.
- Treating prefill/decode split as universally faster.

## Practice

Create a benchmark matrix with short/long prompts and short/long generations. Explain which workload mix is likely to benefit from separate prefill and decode pools.

## References

- [DistServe: Disaggregating Prefill and Decoding](https://arxiv.org/abs/2401.09670)
- [vLLM documentation](https://docs.vllm.ai/)
