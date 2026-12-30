# Local-First Model Escalation: Cost, Latency, and Energy

A system can attempt a task with a small local model and escalate only when the observed result fails validation. This cascade policy lets cheap attempts handle suitable requests while reserving stronger models for unresolved cases.

## Basic architecture
1. Route the request to a local model with bounded time and token budgets.
2. Validate using task-specific checks: schema, tests, citations, or policy rules.
3. Return only if the output passes the required checks.
4. Otherwise escalate to a stronger local model or hosted API.
5. Preserve the original request and validation evidence.

Model-reported confidence alone is not proof of correctness.

## Expected cost
Let C1 be the local attempt cost, p the fraction that fail validation, and C2 the incremental escalation cost. Then expected cost is:

    E[cost] = C1 + p * C2

Include validator and retry costs when material. For latency, the escalation stage is usually paid only by requests that escalate; parallel cascades require a different model.

## Measure the trade-off
Track local acceptance and false-acceptance rates, escalation rate by task, end-to-end success, p50/p95 latency, token/API cost per successful task, energy with explicit measurement boundaries, utilization, and timeouts.

Do not compare owned hardware energy with rented API cost as if they share an accounting boundary. State hardware amortization, idle power, utilization, and transfer assumptions.

## Threshold selection
Choose validation thresholds on development data. Optimize expected cost subject to a maximum error or safety risk. For high-impact tasks, reducing escalation is not a goal if it increases false acceptance.

## Practice
Run coding or structured-extraction tasks through a small local model. Validate JSON schemas or unit tests, then escalate failures to a stronger model. Compare always-strong and always-local baselines using success, p95 latency, cost per success, and escalation rate.

## Pitfalls
Do not escalate only on self-reported uncertainty, ignore validator costs, hide tail latency behind averages, or assume local hardware is free because it is already owned.

## References
- [MLPerf Inference](https://mlcommons.org/benchmarks/inference/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [CodeCarbon](https://codecarbon.io/)

**Key takeaway:** local-first inference is an optimization under quality and risk constraints. Measure cost per successful task and false acceptance, not merely the share handled locally.
