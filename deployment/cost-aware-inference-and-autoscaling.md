# Cost-Aware Inference and Autoscaling

Production inference balances quality, latency, throughput, availability, and cost. Under-provisioning creates queues, timeouts, retries, and cascading failures.

## Measure the system

Track throughput, p50/p95/p99 latency, time to first token, inter-token latency, CPU/GPU utilization, memory, and cost per request or token. Include idle capacity, network, storage, model loading, and retries. For autoregressive LLMs, distinguish prefill from decode workloads.

## Capacity planning

Little's Law: L = arrival_rate * average_time_in_system.

It relates average in-flight work to arrival rate and time in system. It is a planning aid, not a tail-latency guarantee. Load-test realistic bursts, long prompts, and output lengths. GPU memory may limit concurrency before compute utilization reaches 100%.

## Autoscaling signals

Use queue depth, age of oldest request, active sequences, GPU memory pressure, tokens waiting, and latency SLO burn rate. CPU alone is often a poor signal for GPU inference. Account for model loading and warm-up delays.

## Cost controls

Batch compatible requests within latency budgets. Route simple tasks to smaller models. Cache safe reusable work. Apply token limits and cancellation. Benchmark quantization for quality and hardware. Scale down gradually to avoid cold-start storms.

## Safe overload behavior

Define bounded queues, admission control, explicit overload responses, fallback models, and graceful degradation. Do not silently drop high-priority work.

## Pitfalls

Optimizing average latency hides tail failures. Unbounded queues increase memory use. Comparing instance prices without idle time misstates costs. Tokens per second can improve while answer quality degrades.

Set SLOs from user needs and measure over a defined window. Kubernetes HPA reference: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
