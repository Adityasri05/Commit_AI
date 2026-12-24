# Feature Flags for Machine Learning Model Rollouts

A feature flag selects behavior at runtime without requiring a new application deployment. For ML systems it can route requests between model versions, enable a fallback, or gate a capability.

## Rollout pattern

- Dark launch: execute the candidate without exposing its output.
- Shadow traffic: copy eligible requests to the candidate and compare results.
- Canary: route a small controlled fraction of live traffic.
- Progressive rollout: increase exposure only after predefined checks pass.
- Rollback: restore the previous route when guardrails fail.

## Design requirements

Use stable cohorts so a user does not oscillate between models. Log flag evaluation, model version, feature schema, and request ID. Keep old artifacts available during the rollback window. Define safe defaults if the flag service is unavailable. Protect flag changes with authorization and audit logs, and assign expiry dates to temporary flags.

Example: route 5% of eligible requests to model-v2. Monitor task quality, p95 latency, timeout rate, and error rate. Increase exposure only after minimum sample sizes and confidence intervals satisfy the release policy.

## Pitfalls

A flag is not monitoring. Cohorts can be biased if assignment is not randomized. Rollback can fail if feature or database schemas are incompatible. Stale flags create untested code paths.

Exercise: implement deterministic user bucketing with a hash and simulate rollback by changing the routing percentage.

References:
- Martin Fowler, Feature Toggles: https://martinfowler.com/articles/feature-toggles.html
- Google SRE Workbook, Canarying Releases: https://sre.google/workbook/canarying-releases/

Key takeaway: safe model delivery needs controlled exposure, observable cohorts, compatible dependencies, and tested rollback.
