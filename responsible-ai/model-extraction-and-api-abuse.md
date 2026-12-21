# Model Extraction Risks and API Abuse Defenses

A prediction API can expose more information than its owner intends. An attacker may submit carefully selected inputs, observe outputs, and train a substitute model that approximates the original service. This is **model extraction** or model stealing.

The risk depends on output detail, query volume, model value, and the attacker's ability to obtain representative inputs.

## Why output detail matters

Returning full probability vectors, embeddings, confidence scores, or internal explanations may reveal more behavior than a product needs. Returning only the required decision can reduce exposure, but does not eliminate extraction risk; substitutes can sometimes be trained from hard labels alone.

## Defensive controls

- Authenticate clients and apply per-account and per-organization quotas.
- Detect unusual query volume and systematic probing.
- Monitor repeated near-duplicate and boundary-seeking inputs.
- Return only fields needed by the product.
- Protect model artifacts, logs, and internal embeddings.
- Provide abuse reporting and proportionate account enforcement.
- Alert on sudden query-pattern or cost changes.

Rate limits must account for legitimate batch workloads and accessibility needs. One global threshold can block valid customers unfairly.

## Monitoring signals

Look for broad input coverage, repeated queries around decision boundaries, systematic feature variation, and extraction-like query bursts. These are signals, not proof of malicious intent; legitimate testing can look similar.

## Privacy and utility trade-offs

Rounding, noise, or reduced precision may lower leakage but can harm calibration and utility. Differential privacy offers formal guarantees in specific settings when correctly applied; it is not a generic switch that secures every prediction API.

## Incident response

1. Preserve relevant access logs under the retention policy.
2. Identify affected API keys, accounts, models, and time windows.
3. Apply proportionate throttling or credential revocation.
4. Check whether artifacts or sensitive data were also exposed.
5. Rotate secrets if compromise is suspected.
6. Document findings and update detection rules.

Do not collect unnecessary personal data for abuse detection. Restrict security telemetry access and define retention.

## Common pitfalls

- Assuming authentication alone prevents extraction.
- Returning rich probabilities without a product requirement.
- Blocking users solely on one heuristic.
- Logging sensitive request payloads indefinitely.
- Believing rate limits eliminate low-and-slow attacks.
- Confusing extraction with model inversion or membership inference; these are related but distinct threats.

## Practice

Threat-model a public sentiment-classification API. Identify what an attacker can query, what outputs are exposed, observable abuse signals, and how rate limits affect legitimate clients.

## References

- Tramèr et al., *Stealing Machine Learning Models via Prediction APIs* (2016): https://arxiv.org/abs/1609.02943
- [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/)

**Key takeaway:** Prediction APIs are security boundaries. Minimize exposed outputs, monitor usage, and balance abuse prevention with legitimate access.