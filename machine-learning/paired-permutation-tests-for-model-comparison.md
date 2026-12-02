# Paired Permutation Tests for Comparing Models

When two models are evaluated on the same held-out examples, their results are **paired**. A paired statistical test uses that pairing instead of treating the scores as independent. This can make a comparison more sensitive to the differences that actually occur on the same cases.

A paired permutation test asks whether the observed difference could plausibly arise if the two models were interchangeable under the null hypothesis.

## Choose a suitable comparison

For a per-example loss such as log loss or absolute error, let:

    d_i = loss_A(i) - loss_B(i)

The observed mean difference is the average of d_i. Under a paired exchangeability null, swapping the model labels for an example changes d_i to -d_i. Randomly flip the signs of the paired differences to construct a null distribution.

This procedure is suitable only when the exchangeability assumptions are reasonable. If examples are clustered by user, patient, session, or time period, the permutation unit may need to be the whole cluster rather than an individual row.

## NumPy example for paired mean loss

~~~python
import numpy as np

def paired_permutation_test(loss_a, loss_b, n_permutations=20_000, seed=7):
    a = np.asarray(loss_a, dtype=float)
    b = np.asarray(loss_b, dtype=float)

    if a.shape != b.shape or a.ndim != 1 or len(a) == 0:
        raise ValueError("Inputs must be non-empty paired 1D arrays")
    if not np.isfinite(a).all() or not np.isfinite(b).all():
        raise ValueError("Losses must be finite")

    differences = a - b
    observed = differences.mean()

    rng = np.random.default_rng(seed)
    signs = rng.choice([-1.0, 1.0], size=(n_permutations, len(differences)))
    null_means = (signs * differences).mean(axis=1)

    # Two-sided Monte Carlo p-value with a plus-one correction.
    p_value = (
        1 + np.count_nonzero(np.abs(null_means) >= abs(observed))
    ) / (n_permutations + 1)

    return observed, p_value

loss_a = [0.20, 0.35, 0.10, 0.55, 0.30]
loss_b = [0.24, 0.31, 0.15, 0.60, 0.29]
difference, p = paired_permutation_test(loss_a, loss_b)
print("mean loss A - B:", difference, "p-value:", p)
~~~

A negative mean difference means model A has lower average loss in this example. The p-value is not the probability that either model is better; it measures how unusual the observed statistic is under the specified null procedure.

## What about accuracy, F1, or AUC?

For accuracy, a paired test can use per-example correctness differences, as in McNemar-style comparisons. For non-additive metrics such as F1 or AUC, do not blindly apply a sign flip to a vector of per-example metric values. Instead, define a valid paired resampling or permutation procedure that recomputes the metric from the swapped predictions, or use a paired bootstrap when its assumptions fit the evaluation design.

## Reporting responsibly

- Report the observed effect size, not only the p-value.
- State the metric, test set, permutation unit, number of permutations, and random seed.
- Keep the test set untouched during model development.
- Correct for multiple comparisons when testing many candidate models or metrics.
- Consider practical significance: a tiny score difference may not justify extra complexity.

## Common pitfalls

- Comparing models on different examples and calling the test paired.
- Treating correlated rows as independent.
- Choosing the metric after seeing the results.
- Interpreting a p-value as the probability that the null is true.
- Reporting statistical significance without an effect size or confidence interval.

## Practice

Train two classifiers and save their per-example log losses on the same untouched test set. Run the paired permutation test, then repeat with a paired bootstrap confidence interval. Explain whether the estimated improvement is both statistically and practically meaningful.

## References

- [SciPy permutation_test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html)
- [Dietterich: Approximate Statistical Tests for Comparing Supervised Classification Learning Algorithms](https://doi.org/10.1162/089976698300017197)

**Key takeaway:** Model comparisons should preserve the pairing of predictions on the same examples. The permutation scheme must match the metric and the independence structure of the data.
