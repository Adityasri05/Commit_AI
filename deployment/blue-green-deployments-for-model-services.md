# Blue-Green Deployments for ML Model Services

A blue-green deployment maintains two production-like environments. Blue serves current traffic; green hosts the candidate release. After validation, traffic is switched to green. If the release fails, traffic can be routed back.

For ML services, compatibility includes model artifacts, feature schemas, preprocessing, GPU capacity, and prediction behavior—not just application health.

## Deployment sequence

1. Keep blue serving production traffic.
2. Provision green with the new application and model artifact.
3. Verify readiness, model loading, and dependency connectivity.
4. Run smoke tests and representative synthetic or shadow requests.
5. Confirm feature and response schema compatibility.
6. Shift traffic through a routing layer.
7. Monitor latency, errors, resource usage, and quality proxies.
8. Keep blue available during the rollback window.

Long-lived streaming requests need explicit draining behavior during a switch.

## Model-specific checks

- Artifact checksum and model version match the release manifest.
- Tokenizer, preprocessing, and feature transformations are compatible.
- GPU capacity can host both versions during transition.
- Warm-up requests complete before traffic is shifted.
- Readiness checks verify inference capability, not only process liveness.
- Telemetry identifies the model version that served each request.

## Database compatibility

Use expand-and-contract migrations: add backward-compatible fields, deploy code that handles both forms, migrate data, then remove old fields only after consumers have moved. A destructive schema change can make application rollback unsafe.

## Example release manifest

```yaml
service: recommendation-api
release: 2026-12-21.1
model:
  name: ranker
  version: 42
  artifact_sha256: "<verified-artifact-checksum>"
  feature_schema: "v7"
runtime:
  image: "registry.example/recommendation-api:2026-12-21.1"
  health_path: "/ready"
```

The checksum is a placeholder. A pipeline must calculate and verify the actual digest.

## Rollback criteria

Define thresholds before release: error rate, p95 latency, GPU out-of-memory events, invalid output rate, or quality guardrails. Examine important segments so aggregate metrics do not hide localized regressions.

## Common pitfalls

- Switching traffic before model warm-up.
- Forgetting both environments may need GPU capacity simultaneously.
- Removing blue before the rollback window ends.
- Making irreversible database changes.
- Failing to distinguish model versions in telemetry.
- Treating process liveness as proof predictions are valid.

## Practice

Deploy two versions of a small FastAPI classifier behind a local reverse proxy. Route traffic to blue, validate green, switch, inject a controlled failure, and practice rollback. Record model version, latency, and errors for each request.

## References

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Google Cloud blue-green deployment strategy](https://cloud.google.com/deploy/docs/deployment-strategies/blue-green)

**Key takeaway:** Blue-green is a traffic and rollback strategy. Model artifact integrity, feature compatibility, warm-up, capacity, and model-aware monitoring are essential.