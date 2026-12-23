# Prediction Intervals for Regression

A regression model usually predicts a point estimate, but decision-makers often need a range of plausible outcomes. A prediction interval aims to cover a future individual target, not merely uncertainty in the estimated mean.

## Confidence interval versus prediction interval

A confidence interval describes uncertainty about a population quantity such as the conditional mean. A prediction interval includes both uncertainty in that mean and irreducible variation of an individual observation, so it is generally wider.

## Common approaches

- **Parametric intervals:** assume a noise distribution and estimate its variance.
- **Quantile regression:** directly estimate lower and upper conditional quantiles.
- **Ensemble-based intervals:** use variation across fitted models as one uncertainty signal, with limitations.
- **Conformal prediction:** calibrate interval widths on held-out data to obtain finite-sample marginal coverage under exchangeability.

## Split-conformal recipe

1. Split data into training and calibration sets.
2. Fit the regression model on training data.
3. Compute absolute residuals on calibration examples.
4. Choose the appropriate finite-sample residual quantile.
5. Return prediction ± calibrated quantile.

For heteroscedastic data, a learned scale estimate can normalize residuals before calibration, producing adaptive-width intervals.

## Evaluation and pitfalls

Measure empirical coverage and average interval width on untouched test data. Marginal coverage does not guarantee subgroup coverage. Reusing training data for calibration invalidates the simple split-conformal argument. Time dependence and distribution shift can violate exchangeability. A very wide interval may achieve coverage but be useless.

## References

- Angelopoulos and Bates, *A Gentle Introduction to Conformal Prediction*: https://arxiv.org/abs/2107.07511
- Scikit-learn quantile regression: https://scikit-learn.org/stable/auto_examples/linear_model/plot_quantile_regression.html

**Takeaway:** Evaluate intervals using both coverage and sharpness; a useful uncertainty estimate must be calibrated and informative.