# Statistical Canary Analysis for Model Serving

A canary rollout sends a small share of production traffic to a new model or serving version before wider release. The difficult part is deciding whether observed differences are real regressions or ordinary traffic variation.

## Rollout design

1. Deploy the candidate behind a traffic-splitting layer.
2. Route a small, representative fraction of eligible traffic to it.
3. Keep a concurrent control using the current model.
4. Record assignment, model version, request cohort, and outcome.
5. Compare predeclared metrics and safety guardrails.
6. Increase traffic gradually only when evidence supports it.
7. Roll back automatically when a hard guardrail is breached.

## Metrics to compare

- Primary quality: task success, error rate, or delayed business outcome.
- Reliability: timeout rate, 5xx rate, crash rate.
- Performance: p50, p95, and p99 latency.
- Cost: tokens, accelerator time, or cost per successful request.
- Safety: policy violations, refusal failures, or data exposure indicators.

Use per-request denominators and compare equivalent cohorts. A traffic split can be biased if one version receives systematically easier requests.

## Statistical considerations

For a binary outcome, estimate the difference in proportions:

`Δ = p_candidate - p_control`

Report a confidence interval, sample size, and practical effect threshold. Statistical significance is not the same as operational importance. With many metrics or repeated peeking, false alarms increase; predefine sequential-testing rules or use an appropriate sequential method.

For delayed labels, distinguish leading indicators (latency, crashes) from lagging quality outcomes. Do not declare a quality win based only on early infrastructure metrics.

## Example rollout gates

| Stage | Candidate traffic | Gate |
|---|---:|---|
| Shadow | 0% served to users | Compare outputs offline |
| Canary | 1% | No hard safety/reliability breach |
| Limited | 5–10% | Quality within predeclared margin |
| Expansion | 25–50% | Stable metrics across cohorts |
| Full | 100% | Monitoring and rollback remain active |

Percentages are illustrative; choose them based on traffic volume and risk.

## Rollback design

- Keep the previous artifact and configuration available.
- Make rollback a tested operation, not a manual deployment improvisation.
- Preserve logs and candidate predictions for diagnosis.
- Avoid mixing model versions inside one evaluation cohort.
- Re-run a post-rollback health check.

## Common pitfalls

- Comparing candidate traffic from one time window with control traffic from another.
- Ignoring seasonality and request mix.
- Stopping as soon as a favorable p-value appears.
- Using only aggregate metrics that hide a failing subgroup.
- Forgetting delayed labels and model feedback loops.

## Practice

Simulate two model versions with a known small quality regression. Run a traffic split, calculate confidence intervals, inspect subgroup metrics, and test whether the rollout gate catches the regression without excessive false alarms.

## References

- [Google SRE: Canarying Releases](https://sre.google/workbook/canarying-releases/)
- [Evidently AI documentation](https://docs.evidentlyai.com/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

**Key takeaway:** A canary is an experiment in production. Use concurrent controls, representative traffic, predeclared guardrails, and a tested rollback path.
