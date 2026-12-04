# Graceful Shutdown and Request Draining for Model APIs

## Why it matters
Model servers may hold GPU memory, load large weights, process long requests or maintain streaming responses. Abrupt termination drops in-flight work and leaves clients unsure whether a request completed.

Graceful shutdown stops accepting new work, drains active requests within a deadline, then releases resources.

## Shutdown sequence
1. Mark the instance unready so load balancers stop routing new traffic.
2. Stop accepting new connections or queue submissions.
3. Drain in-flight requests and streaming responses.
4. Enforce a maximum drain timeout.
5. Cancel or fail remaining work with a clear retryable response where possible.
6. Close model sessions, database pools and telemetry exporters.
7. Exit before the orchestrator's hard termination deadline.

## Operational design
- Configure readiness separately from liveness.
- Set application drain timeout shorter than platform termination grace period.
- Use request IDs and bounded client retries.
- Use idempotency keys for operations with side effects.
- Track active requests, oldest request age, drain duration and forced cancellations.

## Kubernetes considerations
A pod termination grace period gives the process time to stop. A preStop hook can coordinate readiness changes, but hook execution consumes the same termination budget. Verify load-balancer propagation time rather than assuming it is instantaneous.

## Failure scenarios to test
- SIGTERM during a normal prediction;
- SIGTERM during a streamed generation;
- model initialization while shutdown begins;
- slow downstream dependency;
- drain timeout with active requests;
- rolling deployment with insufficient spare capacity.

## Pitfalls
- Marking readiness false too late allows new traffic during shutdown.
- A drain timeout longer than orchestrator grace period is ineffective.
- Infinite streams can prevent shutdown indefinitely.
- Forced cancellation must not be reported as a successful prediction.
- GPU cleanup varies by runtime; verify resource release in deployment.

## Further reading
- Kubernetes pod termination lifecycle: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- FastAPI lifespan events: https://fastapi.tiangolo.com/advanced/events/

**Practice:** Add a SIGTERM handler and readiness endpoint to a toy inference API, then test shutdown while a slow request is running.