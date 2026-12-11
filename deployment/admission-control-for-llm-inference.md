# Admission Control for LLM Inference Workloads

Inference services have finite memory, compute and provider quota. Accepting every request can create unbounded queues and cascading failures. Admission control decides whether work may enter the system.

## Useful signals

- Estimated input and maximum output tokens
- Queue depth and oldest queue age
- GPU memory and active sequences
- Per-tenant concurrency and rate limits
- Request deadline and priority
- Provider quota and downstream health

## Basic policy

1. Validate request size and authorization.
2. Estimate resource demand conservatively.
3. Reject, defer or route when capacity is insufficient.
4. Reserve capacity atomically before dispatch.
5. Release reservations on success, failure or cancellation.
6. Return a clear retryable response when appropriate.

Token-aware quotas can be more useful than request counts because long prompts and output budgets consume more resources.

## Pitfalls and metrics

Estimation can still overcommit memory. Queueing beyond a request deadline wastes capacity. Per-user quotas must resist session multiplication. Priority classes need starvation protection.

Track accepted/rejected requests, queue wait, deadline misses, active tokens, utilization and per-tenant fairness. Load-test bursts, not just steady traffic.

References: [Kubernetes resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/), [vLLM docs](https://docs.vllm.ai/)
