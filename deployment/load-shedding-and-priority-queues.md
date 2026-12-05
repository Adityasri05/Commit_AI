# Load Shedding and Priority Queues for Inference Services

When requests arrive faster than a model service can process them, queues grow, latency rises, and the service may fail. Load shedding deliberately rejects or defers work to protect the system.

## Queue stability
Let arrival rate be \(\lambda\) requests/second and service capacity be \(\mu\). A queue is unstable when sustained arrival rate exceeds service capacity. Even near saturation, tail latency can rise sharply. Bound queue length and request wait time.

## Priority classes
An inference API might distinguish interactive requests, background batch scoring, and low-priority experiments. Weighted fair scheduling or reserved capacity can prevent starvation. Priority must never become an authorization bypass.

## Load-shedding options
- Reject early with retryable HTTP 429 or 503.
- Apply per-tenant concurrency and rate limits.
- Drop expired requests whose deadlines passed.
- Reduce optional work only when quality policy permits.
- Route to a validated smaller fallback model.
- Pause batch jobs during overload.

Use exponential backoff with jitter; clients should not retry every failure immediately.

## Operational signals
Track queue depth, oldest-request age, p50/p95/p99 latency, rejection rate, model utilization, and per-priority throughput. Use deadlines and cancellation so abandoned client requests do not consume accelerator time indefinitely.

## Pitfalls
Unbounded queues convert overload into memory exhaustion. Aggressive retries amplify incidents. Priority queues can starve low-priority work. Fallback models may have different quality or safety characteristics. A global limit can let one tenant consume all capacity.

## References
- Google SRE Book, Handling Overload: https://sre.google/sre-book/handling-overload/
- Envoy overload manager: https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/overload_manager

**Practice:** simulate burst traffic and compare bounded FIFO, priority scheduling, and early rejection using tail latency and completion rate.
