# Label Shift: Detecting and Correcting Changing Class Priors

A deployed classifier may face a different class balance from the one seen during training. For example, a fraud detector trained on a dataset with 2% fraud may later receive a stream with 8% fraud. If the class-conditional feature distributions remain stable, this is called **label shift** or **prior probability shift**.

Label shift is one specific kind of distribution shift. It is not the same as covariate shift or concept drift.

## The assumption

Let source denote the training distribution and target denote the deployment distribution.

Label shift assumes:

\[
P_t(Y)\ne P_s(Y),\qquad P_t(X\mid Y)=P_s(X\mid Y)
\]

The class prior changes, but the distribution of features within each class remains stable. This assumption is strong and should be investigated rather than accepted automatically.

## Why predictions become miscalibrated

A classifier trained under source priors estimates probabilities associated with the source population. Under label shift, Bayes' rule gives a prior-corrected posterior:

\[
P_t(y\mid x)\propto
P_s(y\mid x)\frac{P_t(y)}{P_s(y)}
\]

After multiplying each class probability by its target-to-source prior ratio, normalize the values so they sum to one.

This correction is meaningful only when the label-shift assumption is plausible and the source probabilities are sufficiently useful.

## Estimating target class priors

One approach is Black Box Shift Estimation (BBSE). On a labeled source validation set, estimate a confusion matrix C whose entry C[i,j] is the probability that a true class i is predicted as class j.

Let q be the vector of predicted-class frequencies on unlabeled target data. Under label shift:

\[
q=C^T\pi_t
\]

where \(\pi_t\) is the unknown vector of target class priors. Solve this system, preferably with a non-negative constrained estimator when numerical stability matters.

~~~python
import numpy as np

# C[i, j] = P(predicted class j | true class i), estimated
# from a labeled source validation set.
# q_target[j] = fraction of target predictions assigned to class j.

raw_priors, *_ = np.linalg.lstsq(C.T, q_target, rcond=None)
target_priors = np.clip(raw_priors, 0.0, None)
target_priors /= target_priors.sum()

residual = np.linalg.norm(C.T @ target_priors - q_target)
print("Estimated target priors:", target_priors)
print("Fit residual:", residual)

# Apply prior correction to source-posterior probabilities.
ratios = target_priors / np.clip(source_priors, 1e-8, None)
corrected = source_probabilities * ratios[None, :]
corrected /= np.clip(corrected.sum(axis=1, keepdims=True), 1e-12, None)
~~~

The example is a diagnostic baseline. In production, estimate priors with a constrained method, quantify uncertainty, verify class ordering, and check that the confusion matrix is well-conditioned.

## Diagnostics and validation

1. Compare class-conditional feature behavior on labeled historical samples where possible.
2. Check whether the target prediction distribution can be explained by a prior change.
3. Inspect the condition number and residual of the confusion-matrix system.
4. Obtain delayed target labels and evaluate corrected probabilities.
5. Compare calibration, log loss, Brier score, precision, and recall before and after correction.
6. Monitor subgroups: a population-level prior correction can hide subgroup-specific changes.

A confusion matrix with nearly indistinguishable rows cannot reliably identify changing class priors. The method becomes unstable when the classifier cannot separate classes.

## When label-shift correction fails

- The relationship P(X given Y) changes as well.
- New classes appear or known classes disappear.
- The target data does not represent actual production traffic.
- The classifier's error behavior changes across domains.
- Source class priors are zero or estimated unreliably.
- The correction is applied to scores that are not meaningful source posteriors.

If the feature-to-label relationship changes, obtain fresh labels and investigate concept drift rather than relying on prior correction.

## Practice

Train a binary classifier on a dataset with balanced classes. Create a target sample by changing only the class proportions while preserving examples within each class. Compare uncorrected and corrected probabilities using Brier score and log loss. Then change the class-conditional feature distribution and observe why the correction no longer works.

## References

- [Lipton, Wang and Smola, Detecting and Correcting for Label Shift with Black Box Predictors](https://arxiv.org/abs/1802.03916)
- [Scikit-learn: Probability calibration](https://scikit-learn.org/stable/modules/calibration.html)

**Key takeaway:** Label-shift correction adjusts class priors, not arbitrary distribution changes. Verify the class-conditional stability assumption and the numerical quality of the prior estimator before trusting corrected probabilities.
