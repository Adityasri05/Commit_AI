# Circuit Breakers and Timeouts for Model Services

An inference API may depend on a feature store, vector database, model server or external LLM provider. If one dependency slows down, requests can pile up and exhaust threads, memory and connections.

## Three controls
- **Timeout:** bound how long a caller waits.
- **Retry:** repeat transient failures with bounded exponential backoff and jitter; retry only when safe.
- **Circuit breaker:** after repeated failures, stop calls temporarily. After cooldown, allow limited probes before closing again.

```text
CLOSED --failure threshold--> OPEN
OPEN --cooldown elapsed--> HALF_OPEN
HALF_OPEN --probe succeeds--> CLOSED
HALF_OPEN --probe fails-----> OPEN
```

## Practical policy
Set dependency timeouts below the overall request deadline. Propagate cancellation. Limit concurrent calls and queue length. Use fallbacks only when semantics are safe; stale fraud scores, for example, may be worse than an explicit failure.

## Observability
Track timeout rate, retry count, breaker state, fallback use and end-to-end latency. Include dependency and model versions in traces.

## Pitfalls
Retrying a non-idempotent tool call may duplicate side effects. Aggressive retries amplify overload. A fallback can hide quality degradation. Tune thresholds to actual traffic.

## References
- Microsoft Circuit Breaker pattern: https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker
- Google SRE, cascading failures: https://sre.google/sre-book/addressing-cascading-failures/
