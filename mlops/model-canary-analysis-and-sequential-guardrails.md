# Canary Analysis for Machine Learning Releases

A canary routes a small share of production traffic to a new model while most users remain on the stable version. It limits blast radius only when assignment, metrics and rollback rules are explicit.

## Release sequence
1. Validate the artifact and offline evaluation.
2. Deploy with no user traffic and run smoke tests.
3. Route a small, representative traffic fraction to the candidate.
4. Compare latency, errors, resource use and task outcomes.
5. Increase traffic in stages only when guardrails pass.
6. Roll back when a guardrail is breached.

## Metrics and statistical caution
Track p95 latency, timeout rate, malformed output rate and resource use. For delayed labels, treat proxy metrics cautiously and wait for mature outcomes. Segment by important cohorts so averages do not hide regressions.

Small canaries are noisy. Predefine the primary metric, minimum sample size, observation window and stopping rules. Avoid repeatedly checking significance and stopping at a convenient moment; use sequential methods designed for continuous monitoring.

## Rollback checklist
Keep the previous model and compatible feature pipeline available. Make routing reversible, log model versions, and test rollback. A rollback may also require reverting tokenizer, prompt, schema or feature changes.

## References
- Google SRE canarying: https://sre.google/workbook/canarying-releases/
- ML Test Score: https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/
