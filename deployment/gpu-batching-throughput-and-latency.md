# GPU Inference Batching: Throughput and Latency

Batching combines requests into one accelerator execution. It can increase throughput while adding queue delay. Dynamic batching collects requests for a bounded window; continuous batching admits and removes autoregressive sequences as they progress.

## Measure the right quantities

- Requests/sec and tokens/sec are different throughput measures.
- TTFT measures time until the first generated token.
- Inter-token latency measures generation cadence.
- Queue delay, p50/p95/p99, memory and GPU utilization explain trade-offs.

Little's Law, `L = lambda * W`, relates average in-flight work to arrival rate and time in the system.

## Tuning workflow

Establish a single-request baseline, sweep batch size and queue delay, then test realistic input/output length distributions. Measure open-loop and closed-loop load, cancellation, overload and memory pressure. Select settings against an explicit latency SLO.

## Pitfalls

Large batches can cause out-of-memory failures and head-of-line blocking. Identical short benchmark inputs misrepresent production. Monitor tenant fairness, request deadlines and cancellation propagation.

Further reading: [Triton dynamic batching](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html) · [vLLM](https://docs.vllm.ai/)
