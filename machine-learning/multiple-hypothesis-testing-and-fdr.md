# Multiple Hypothesis Testing and False Discovery Rate

When an ML experiment tests one hypothesis, a significance threshold such as 0.05 has a familiar interpretation. When it tests hundreds or thousands of hypotheses—features, model variants, subgroups, or A/B metrics—the chance of seeing false positives increases.

Multiple-testing correction helps control this risk. It does not repair biased experiments, data leakage, p-hacking, or poorly chosen hypotheses.

## Two different error controls

- **Family-wise error rate (FWER):** probability of making at least one false rejection in a family of tests.
- **False discovery rate (FDR):** expected proportion of false rejections among all rejected hypotheses, with the convention that the proportion is zero when there are no rejections.

FWER control is stricter. FDR control is often useful when screening many candidate signals and some false discoveries can be tolerated.

## Common procedures

### Bonferroni

For m tests and desired family-wise level alpha, compare each p-value with alpha divided by m. Equivalently, multiply each p-value by m and cap at 1.

It is simple and controls FWER under arbitrary dependence, but can be conservative when many tests are correlated.

### Benjamini-Hochberg

Sort p-values from smallest to largest. Find the largest rank i for which:

\[
p_{(i)}\leq \frac{i}{m}\alpha
\]

Reject hypotheses up to that rank. The procedure controls FDR under independence and certain positive-dependence conditions.

For more general dependence, Benjamini-Yekutieli is more conservative. The choice should match the dependence structure and the scientific goal.

## Python example

~~~python
from statsmodels.stats.multitest import multipletests

p_values = [0.001, 0.008, 0.021, 0.034, 0.19, 0.42]

reject, adjusted_p, _, _ = multipletests(
    p_values,
    alpha=0.05,
    method="fdr_bh",
)

for index, (p, p_adj, keep) in enumerate(
    zip(p_values, adjusted_p, reject), start=1
):
    print(index, p, p_adj, bool(keep))
~~~

The adjusted values returned by the library are adjusted p-values. State the method and alpha in reports; do not call every adjusted p-value a universally interchangeable q-value.

## A practical ML experimentation workflow

1. Define the family of hypotheses before inspecting results.
2. Identify primary and exploratory outcomes.
3. Use a suitable test and check its assumptions.
4. Apply a correction across the full relevant family, not only the favorable results.
5. Report effect sizes and confidence intervals alongside adjusted p-values.
6. Validate promising findings on fresh data or a new experiment.
7. Preserve the experiment plan, exclusions, and analysis code.

If many models are repeatedly evaluated against the same validation set, multiple-testing correction alone does not fully solve adaptive overfitting. Use nested validation, a protected test set, or fresh confirmation data.

## Common pitfalls

- Correcting only the tests that were reported while hiding the full number attempted.
- Treating a statistically significant result as practically important.
- Ignoring dependence between tests.
- Selecting a correction after seeing which one makes a result significant.
- Running repeated experiments until one passes a threshold.
- Confusing FDR with the probability that one particular discovery is false.

## Practice

Simulate 1,000 independent null hypotheses and compare the number of false positives with no correction, Bonferroni, and Benjamini-Hochberg. Then add a small set of real effects and compare how many are discovered under each method.

## References

- [Benjamini and Hochberg, Controlling the False Discovery Rate](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)
- [statsmodels: Multiple testing](https://www.statsmodels.org/stable/generated/statsmodels.stats.multitest.multipletests.html)

**Key takeaway:** Testing many hypotheses changes the meaning of a nominal p-value. Choose FWER or FDR control before analysis, report the full testing context, and confirm discoveries on new evidence.
