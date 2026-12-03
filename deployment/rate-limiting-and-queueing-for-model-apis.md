# Rate Limiting and Queueing for Model APIs

Model servers have finite GPU memory, compute and concurrency. Unbounded requests create queue growth, timeouts and cascading failures. Admission control protects latency and availability.

## Controls
- **Token bucket:** refill at rate r, allow burst capacity b; requests consume tokens.
- **Concurrency limit:** cap in-flight requests to protect memory.
- **Bounded queue:** reject or shed load when waiting work exceeds a safe limit.
- **Per-tenant quota:** prevent one client monopolizing capacity.
- **Deadline propagation:** cancel work that cannot meet the caller's deadline.

For LLMs, request count alone is a weak cost proxy. Estimate input/output tokens and enforce both request and token budgets.

## API behavior
Return HTTP 429 for quota exhaustion and include a retry hint. Use 503 for temporary overload. Clients should respect Retry-After and use exponential backoff with jitter. Avoid retrying non-idempotent operations without idempotency support.

## Capacity exercise
Load-test realistic prompt/output lengths. Increase concurrency gradually and track p50/p95/p99 latency, queue wait, GPU memory, token throughput and error rate. Set queue limits from a latency objective, not an arbitrary large number.

## Pitfalls
Retries without jitter synchronize clients. A queue that never rejects converts overload into extreme tail latency. Global limits can starve small tenants. Streaming endpoints need cancellation and disconnect handling.

## References
- RFC 6585 (429): https://www.rfc-editor.org/rfc/rfc6585
- Google SRE, Handling Overload: https://sre.google/sre-book/handling-overload/
