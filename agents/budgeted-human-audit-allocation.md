# Budgeted Human Audit Allocation for AI Agents

Agent monitoring often uses a cheap detector to rank actions for review, followed by a human or stronger verifier. A high detector AUROC does not guarantee that a limited audit budget catches the most consequential failures. If the detector systematically misses one violation category, audits can become concentrated on easy-to-detect issues while another category receives almost no scrutiny.

## Problem formulation

Assume each agent action has an unknown violation label y, a category c, a detector score s, and a potential harm h. An audit budget B allows only B actions to be reviewed. Pure top-score selection chooses the B largest scores. This is optimal only under restrictive assumptions: scores must rank the target loss correctly, labels must be comparable across categories, and the evaluation distribution must match deployment.

A practical oversight objective is to minimize expected undetected harm, not maximize detector accuracy:

\[
L = \sum_i P(\text{violation}_i\mid x_i)\, h_i\, P(\text{miss}_i\mid \text{not audited})
\]

The quantities are uncertain; use them as explicit assumptions, not as ground truth.

## A defensible audit policy

1. Define a violation taxonomy with mutually understandable categories and examples.
2. Maintain a random-audit floor so low-scoring actions can still reveal blind spots.
3. Reserve capacity for high-severity categories even when detector confidence is low.
4. Use risk-weighted ranking within each category, then allocate the remaining budget across categories.
5. Record inclusion probabilities so estimates can correct for non-uniform sampling.
6. Reassess allocation when category prevalence or detector performance changes.

A simple allocation can combine a fixed exploration quota, a minimum quota for critical categories, and the remaining budget proportional to estimated risk. Avoid hard-coded category shares indefinitely: they should be justified by threat modeling and revised from evidence.

## Measuring oversight quality

Report more than precision among audited actions:

- **Violation discovery rate:** violations found per audited action, by category.
- **Estimated missed harm:** use sampling weights to estimate violations among unaudited actions.
- **Category coverage:** fraction of categories receiving meaningful audit exposure.
- **Time-to-detection:** delay between a violation and its discovery.
- **Calibration:** whether predicted risk corresponds to observed frequency within relevant slices.
- **Audit cost:** reviewer time and escalation effort, not just number of samples.

For unequal audit probabilities, a Horvitz–Thompson estimate of total violations is \(\hat{T}=\sum_{i\in A} y_i/\pi_i\), where A is the audited set and \(\pi_i\) is the known inclusion probability. This estimator depends on a valid sampling design; never invent probabilities after selection.

## Worked design exercise

Imagine an agent with actions grouped into data access, external communication, financial changes, and ordinary navigation. Build a synthetic stream with different violation rates and detector recall by category. Compare (a) top-score-only auditing, (b) uniform random auditing, and (c) a hybrid policy with random exploration and category minimums. Plot violations discovered and estimated missed harm as B changes.

## Pitfalls

- Optimizing detector AUROC while ignoring the audit policy.
- Treating unreviewed actions as safe labels.
- Allocating zero audits to categories with low detector scores.
- Ignoring severity and downstream impact.
- Changing the policy without preserving audit logs and inclusion probabilities.
- Reporting a single aggregate rate that hides category-level starvation.

## References

- Fakhreddine, *Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It* (December 2026 preprint): https://arxiv.org/search/?query=Audit+Starvation&searchtype=all
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework

**Key takeaway:** Oversight is a sampling and resource-allocation problem as much as a detection problem. Measure what the audit process fails to inspect.