# Subgroup Threshold Trade-offs in Fairness Audits

A binary classifier converts a score into a decision using threshold (t): predict positive when (s(x)\ge t). The same threshold can produce different error rates across groups because score distributions and base rates may differ.

## Metrics to inspect
For each relevant group, report true positive rate (TPR), false positive rate (FPR), precision, selection rate, calibration and sample size. Include uncertainty intervals: small subgroups can produce unstable percentages.

Equalized odds asks for similar TPR and FPR across groups. Predictive parity asks for similar precision. These goals can conflict, particularly when base rates differ; no one metric is a universal fairness certificate.

## Audit workflow
1. Define the decision, affected groups and potential harms with stakeholders.
2. Check label quality and historical bias.
3. Evaluate score quality and subgroup representation.
4. Plot ROC and precision-recall curves per group.
5. Compare common and candidate group-specific thresholds as analysis, not automatic deployment policy.
6. Quantify uncertainty and operational impact.
7. Document legal, ethical and governance constraints before changing policy.

## Example
If a group has 100 actual positives and 82 are predicted positive, TPR is 0.82. If it has 200 actual negatives and 30 are predicted positive, FPR is 0.15. Always show denominators.

## Pitfalls
Group-specific thresholds can raise legal and policy concerns. Aggregate metrics hide intersectional harms. Removing protected attributes does not remove proxies. Threshold tuning cannot repair biased labels or missing representation. Monitor after deployment as populations change.

## References
- [Fairlearn](https://fairlearn.org/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).