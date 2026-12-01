# Ordinal Regression for Ordered Categories

Some prediction targets are categories with a natural order, but the distance between categories is not necessarily numeric. Examples include customer ratings (poor, fair, good, excellent), disease severity (mild, moderate, severe), and support-ticket priority.

Treating these labels as unrelated classes discards their order. Treating them as ordinary numbers assumes equal spacing. **Ordinal regression** models the ordering while avoiding that equal-distance assumption.

## Ordinal versus nominal classification

- **Nominal:** categories have no natural order, such as browser type.
- **Ordinal:** categories have an order, such as low < medium < high.
- **Regression:** the target is numeric and arithmetic differences have a defined meaning.

For ordinal labels, predicting high instead of medium is usually less severe than predicting high instead of low. A standard accuracy score does not express this distinction.

## Cumulative link models

A common approach is the proportional-odds cumulative logit model. It models the probability that the response is at or below each category threshold:

\[
\log\frac{P(Y\leq j\mid x)}{P(Y>j\mid x)}
=\theta_j-x^T\beta
\]

The thresholds \(\theta_j\) are ordered. The coefficient vector \(\beta\) is shared across thresholds under the proportional-odds assumption.

The model estimates cumulative probabilities and obtains individual category probabilities by taking differences between adjacent cumulative probabilities.

## Python example with statsmodels

~~~python
import pandas as pd
from statsmodels.miscmodels.ordinal_model import OrderedModel

# Keep category order explicit; do not rely on alphabetical sorting.
y_ordered = pd.Categorical(
    y,
    categories=["low", "medium", "high", "critical"],
    ordered=True,
)

# X should contain predictor columns only; do not add a constant.
model = OrderedModel(X, y_ordered, distr="logit")
result = model.fit(method="bfgs", disp=False)

print(result.summary())
probabilities = result.model.predict(result.params, exog=X[:5])
print(probabilities)
~~~

This example assumes the input data has already been cleaned and the category order is correct. Check the installed statsmodels version and its OrderedModel API before integrating the example into a larger pipeline.

## The proportional-odds assumption

The shared-slope assumption means a predictor has the same direction and strength across cumulative category splits. This can be too restrictive. Diagnose fit and residual behavior, and consider partial proportional-odds or alternative ordinal models when the assumption is implausible.

## Evaluation

Report more than exact accuracy:

- **Mean absolute error on rank codes:** interpretable as average category distance, but depends on the chosen rank scale.
- **Quadratic weighted kappa:** measures agreement while penalizing larger disagreements more heavily.
- **Confusion matrix:** shows whether errors are mostly to adjacent or distant categories.
- **Per-class precision and recall:** important when extreme categories are rare.
- **Calibration:** check whether predicted category probabilities match observed frequencies.

Always document the category order and the metric convention. Weighted kappa implementations can differ in how weights are defined.

## Practical workflow

1. Confirm that the target categories have a defensible order.
2. Preserve the order explicitly in preprocessing and evaluation.
3. Fit a nominal classifier as a baseline.
4. Fit an ordinal model and inspect its assumptions.
5. Evaluate rank-aware errors and per-category performance.
6. Check calibration and performance on rare extreme categories.
7. Review the cost of different mistakes with domain experts.

## Common pitfalls

- Encoding categories as 1, 2, 3 and using ordinary regression without justifying equal spacing.
- Using nominal classification when the order matters to the task.
- Assuming the proportional-odds assumption always holds.
- Reporting only accuracy and hiding the distance between errors.
- Allowing preprocessing to reorder target categories.
- Treating ordinal severity predictions as diagnoses or decisions without appropriate human oversight.

## Practice

Build a model to predict four ordered service-priority levels. Compare multinomial logistic regression with an ordinal logistic model. Inspect the confusion matrices, mean absolute rank error, weighted kappa, and calibration for the highest-priority class.

## References

- [statsmodels: OrderedModel](https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html)
- [Agresti, Analysis of Ordinal Categorical Data](https://onlinelibrary.wiley.com/doi/book/10.1002/9780470594001)

**Key takeaway:** Ordinal regression respects category order without automatically assuming equal numeric spacing. Its assumptions and rank-aware evaluation should be made explicit.
