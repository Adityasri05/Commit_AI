# Feature Attribution Stability Audits

Feature explanations can change when the training sample, random seed, model version, or input changes slightly. A single SHAP or permutation-importance plot hides this instability.

## What stability means

An explanation method assigns importance scores or ranks to features. A stability audit asks whether those explanations remain similar under reasonable perturbations.

Useful perturbations include bootstrap resampling, different random seeds, realistic input perturbations, model retraining, and alternative background samples.

## Practical audit

1. Define the prediction population and explanation method.
2. Fit several models using controlled resamples.
3. Compute explanations on the same fixed evaluation cohort.
4. Compare rank correlation, top-k overlap, and score dispersion.
5. Repeat for important subgroups.
6. Investigate features whose importance changes sharply.

## Interpretation cautions

Correlated features can share or exchange attribution. Different explanation methods answer different questions. Stability does not prove causal relevance or fairness. A stable spurious feature is still spurious.

## Release checklist

Record model and explainer versions, background data, preprocessing, random seeds, perturbation design, and aggregation rule. Show uncertainty bands or rank distributions instead of presenting one ranking as definitive.

## Useful metrics

- Spearman rank correlation across runs
- Jaccard overlap of top-k features
- Standard deviation or interquartile range of attribution scores
- Stability by subgroup and model version

## Further reading

- SHAP documentation: https://shap.readthedocs.io/
- Yeh et al., *On the (In)fidelity and Sensitivity of Explanations*: https://arxiv.org/abs/1901.09392

**Takeaway:** Treat explanations as estimates with their own uncertainty. Audit reproducibility before using them to justify consequential decisions.