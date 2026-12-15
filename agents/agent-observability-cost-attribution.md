# Observability and Cost Attribution for AI Agents

Agent traces should explain not only the final answer but the path taken: model calls, tool invocations, retrieval, retries, state transitions, latency and outcome. Use one trace per user task and child spans for meaningful operations.

## Trace attributes

Record correlation ID, workflow/model version, tool name, attempt number, duration, token counts and sanitized error category. Never capture secrets or unrestricted private payloads.

## Cost attribution

Estimate task cost as the sum of model input/output token charges, tool/API charges and infrastructure use. Record cached tokens and pricing version where available; label estimates when billing data is delayed.

## Operational metrics

Track task success, tool failure, retry rate, loop depth, p95 latency, cost per successful task and human-escalation rate. Segment by workflow version and task type.

## Privacy and sampling

Redact credentials and personal data before telemetry leaves the process. Apply retention limits and access controls. Sampling high-volume successes must not erase failures or distort reliability metrics.

Further reading: [OpenTelemetry concepts](https://opentelemetry.io/docs/concepts/) · [GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
