# Serving Mixture-of-Experts Models for Agent Workloads

Mixture-of-Experts (MoE) language models use a router to activate a small subset of feed-forward experts for each token. This increases parameter capacity without activating every parameter on every token, but serving cost is not determined by active parameter count alone.

## Basic architecture

An MoE layer contains a router, top-k expert selection, expert feed-forward networks, and dispatch/combine operations. A simplified output is:

`y = Σ(i in TopK(x)) p_i(x) E_i(x)`

where p_i is a routing weight and E_i is an expert network.

## Why agent workloads differ

An agent request may contain several model calls: planning, tool selection, tool-result interpretation, and final response. Each phase has different prompt lengths, generation lengths, and expert-routing patterns. Treating the workflow as one homogeneous batch can waste memory bandwidth or create contention.

A **workflow slice** is a request segment with a known role or workload profile. Slices can help a scheduler reason about batching, cache reuse, and expert placement while preserving request isolation.

## Main serving bottlenecks

1. Expert weight movement across devices.
2. All-to-all communication during token dispatch.
3. Load imbalance when popular experts receive more tokens.
4. Small, irregular batches between agent tool calls.
5. Competition among weights, KV caches, and activations for device memory.

## Measurements

Report end-to-end workflow latency as well as per-call latency. Track p50/p95/p99 latency, tokens per second, expert-token counts, communication time, GPU memory, and cost per completed task. Compare equivalent quality and concurrency settings.

## Practical experiment

Use an available MoE inference engine and fixed multi-step agent traces. Compare ordinary continuous batching with phase-aware batching and supported expert-placement policies. Keep prompts, model revision, concurrency, and output limits fixed. Evaluate successful task completion as well as throughput.

## Common pitfalls

- Assuming sparse activation makes communication negligible.
- Optimizing token generation while ignoring tool-call gaps.
- Comparing systems at different quality or concurrency levels.
- Overfitting expert placement to one prompt distribution.
- Ignoring fairness when one workflow slice monopolizes resources.

## Further reading

- [Efficient Serving of LLM Agents on MoE Models (arXiv:2612.44757)](https://arxiv.org/abs/2612.44757)
- [DeepSpeed-MoE](https://www.deepspeed.ai/tutorials/mixture-of-experts/)
- [vLLM documentation](https://docs.vllm.ai/)

**Key takeaway:** MoE serving for agents is a workflow scheduling and data-movement problem as much as a neural-network computation problem.