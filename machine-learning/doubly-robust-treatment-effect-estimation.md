# Doubly Robust Estimation for Treatment Effects

Causal inference often requires adjusting for observed differences between treated and untreated groups. Two common approaches are outcome regression and propensity-score weighting. A **doubly robust** estimator combines both.

For the average treatment effect (ATE), the augmented inverse-probability weighted (AIPW) estimator is a widely used example.

## Setup and assumptions

Let:

- T be a binary treatment indicator.
- Y be the observed outcome.
- X be pre-treatment covariates.
- e(X) = P(T=1 given X) be the propensity score.
- m1(X) = E[Y given T=1, X] be the treated outcome model.
- m0(X) = E[Y given T=0, X] be the control outcome model.

The target is:

\[
ATE=E[Y(1)-Y(0)]
\]

A standard observational interpretation requires consistency, conditional exchangeability given X, and positivity. In plain language, treatment and outcomes must be well-defined, the measured covariates must be sufficient to control confounding, and comparable units must have a non-zero chance of either treatment.

No estimator can remove bias from important unmeasured confounders merely by combining two models.

## The AIPW score

For each observation, calculate:

\[
\psi_i =
m_1(X_i)-m_0(X_i)
+\frac{T_i(Y_i-m_1(X_i))}{e(X_i)}
-\frac{(1-T_i)(Y_i-m_0(X_i))}{1-e(X_i)}
\]

The estimated ATE is the average of these scores.

The estimator is called doubly robust because, under the identification assumptions and regularity conditions, it can remain consistent if either the propensity model or the outcome regression models are correctly specified. This does not mean it is protected when both are wrong, when overlap fails, or when the identification assumptions are false.

## A small implementation

~~~python
import numpy as np

def aipw_ate(y, treatment, propensity, mu1, mu0, clip=0.01):
    y = np.asarray(y, dtype=float)
    treatment = np.asarray(treatment, dtype=int)
    propensity = np.asarray(propensity, dtype=float)
    mu1 = np.asarray(mu1, dtype=float)
    mu0 = np.asarray(mu0, dtype=float)

    # Clipping limits extreme inverse weights; report the chosen threshold.
    e = np.clip(propensity, clip, 1.0 - clip)

    score = (
        mu1 - mu0
        + treatment * (y - mu1) / e
        - (1 - treatment) * (y - mu0) / (1 - e)
    )
    return score.mean()

ate = aipw_ate(y, treatment, propensity, predicted_y1, predicted_y0)
print("Estimated ATE:", ate)
~~~

The arrays must be aligned row by row. The outcome predictions mu1 and mu0 should represent each observation's predicted outcome under treatment and control, respectively. Propensity scores should be estimated from pre-treatment features only.

## Why cross-fitting matters

Flexible machine-learning models can overfit the same observations used to calculate their treatment-effect scores. Cross-fitting reduces this problem:

1. Split data into folds.
2. Fit propensity and outcome models on all but one fold.
3. Predict propensity, treated outcome, and control outcome for the held-out fold.
4. Repeat so every observation receives out-of-fold predictions.
5. Calculate the AIPW scores from those predictions.

For formal inference with flexible nuisance models, use an estimator implementation that supports the appropriate cross-fitting and variance procedure. A simple standard error from arbitrary in-sample predictions may be misleading.

## Diagnostics

- Plot propensity-score distributions by treatment group.
- Check overlap and identify regions with very small or large propensities.
- Report how many values were clipped and why.
- Compare outcome-only, weighting-only, and doubly robust estimates.
- Use confidence intervals and sensitivity analysis.
- Consider clustered or design-aware uncertainty when treatment was assigned by group.

Trimming or clipping can reduce variance but changes the effective target population or estimator. Explain the decision rather than hiding it.

## Common pitfalls

- Using post-treatment variables as confounders.
- Assuming doubly robust means assumption-free.
- Ignoring positivity violations and extreme weights.
- Estimating nuisance models and evaluating them on the same rows without suitable safeguards.
- Reporting a point estimate without uncertainty.
- Treating the ATE as the effect for every individual.

## Practice

Create a synthetic randomized dataset where the true treatment effect is known. Compare outcome regression, inverse-probability weighting, and AIPW. Then introduce a misspecified propensity model while keeping the outcome model correct, and reverse the experiment. Finally, introduce poor overlap and observe the instability.

## References

- [Bang and Robins, Doubly Robust Estimation in Missing Data and Causal Inference Models](https://doi.org/10.1111/j.1541-0420.2005.00377.x)
- [EconML documentation](https://econml.azurewebsites.net/)
- [Causal Inference: What If — Hernán and Robins](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/)

**Key takeaway:** Doubly robust estimators combine treatment assignment and outcome models, but still depend on credible causal assumptions, overlap, careful nuisance estimation, and honest uncertainty reporting.
