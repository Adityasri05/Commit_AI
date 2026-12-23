# Tail-Latency Budgeting for LLM Pipelines

An LLM application often performs several sequential operations: authentication, retrieval, reranking, model prefill, token generation, and response streaming. Users experience the combined latency, not the speed of one component.

## End-to-end latency

For sequential stages, total latency is approximately the sum of stage latencies plus queueing and network overhead. In parallel branches, the slowest required branch often determines completion time.

Track time to first token (TTFT), inter-token latency (ITL), total completion time, p50/p95/p99 latency, queue wait, and timeout rates. Averages can hide the slow requests that dominate user frustration.

## Allocate a latency budget

Start with an end-to-end objective, then assign budgets to retrieval, reranking, prefill, generation, and external tools. Measure distributions under realistic concurrency; do not simply divide the total budget equally.

## Practical method

1. Instrument each stage with trace IDs and monotonic timestamps.
2. Collect latency histograms by request class and output length.
3. Identify queueing and fan-out amplification.
4. Set per-stage timeouts and an overall deadline.
5. Define graceful degradation: smaller retrieval set, cheaper model, or clear timeout response.
6. Load-test burst traffic and long-tail prompts.

## Common mistakes

- Summing p95 values as if they exactly equal end-to-end p95.
- Ignoring queueing and concurrency.
- Comparing requests with different output lengths.
- Retrying without a remaining-deadline budget.
- Optimizing average latency while p99 remains unacceptable.

## Further reading

- Google SRE Book, *Service Level Objectives*: https://sre.google/sre-book/service-level-objectives/
- MLPerf Inference: https://mlcommons.org/benchmarks/inference-datacenter/

**Takeaway:** Set an end-to-end latency objective, instrument every stage, and manage tail behavior with deadlines and explicit degradation paths.