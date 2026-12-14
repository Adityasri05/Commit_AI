# Proper Scoring Rules and CRPS

## Why point error is not enough

A point forecast gives one estimate. A probabilistic forecast describes uncertainty, for example with a predictive distribution or many sampled future outcomes. Evaluating only the mean with MAE or RMSE ignores whether the predicted uncertainty is useful and calibrated.

A **scoring rule** assigns a numerical penalty to a probabilistic prediction after the outcome is observed. It is *proper* when reporting the forecaster's true belief minimizes expected score. Strict propriety makes the truthful distribution the unique optimum under suitable assumptions.

## Log score and Brier score

For a predicted probability distribution \(p\) and observed outcome \(y\), the negative log score is

\[
S(p,y)=-\log p(y)
\]

For a binary event with predicted probability \(p\) and outcome \(y\in\{0,1\}\), the Brier score is

\[
BS=(p-y)^2
\]

Lower is better for both. Log score strongly penalizes assigning near-zero probability to an event that occurs.

## Continuous Ranked Probability Score

For predictive CDF \(F\) and observed scalar outcome \(y\),

\[
CRPS(F,y)=\int_{-\infty}^{\infty}(F(z)-\mathbb{1}[z\geq y])^2 dz
\]

CRPS evaluates the full predictive distribution and has the same units as the target. It rewards both calibration and concentration, unlike checking interval coverage alone.

For samples \(x_1,\ldots,x_M\) from the forecast distribution, an empirical estimate is

\[
CRPS\approx \frac{1}{M}\sum_i |x_i-y|
-\frac{1}{2M^2}\sum_{i,j}|x_i-x_j|
\]

The first term measures distance to the observation; the second rewards an appropriately concentrated forecast distribution.

## Practical evaluation

- Evaluate forecasts at the actual operational horizon.
- Compare against a simple probabilistic baseline.
- Report scores by important segments and time periods.
- Check calibration separately using reliability diagrams or interval coverage.
- Use paired time-aware comparisons; adjacent forecast errors are often dependent.
- Preserve the same target definition and missing-data policy across models.

## Pitfalls

A narrow forecast can look sharp but be badly miscalibrated. A very wide forecast may achieve coverage but be operationally useless. Do not compare scores computed on different subsets or target transformations without explaining the scale.

## Practice

Generate samples from a normal predictive distribution for each test point. Compute empirical CRPS and compare a well-calibrated model with one that is systematically too narrow. Plot score by horizon.

## References

- [Gneiting & Raftery (2007), Strictly Proper Scoring Rules, Prediction, and Estimation](https://doi.org/10.1198/016214506000001437)
- [Properscoring Python package](https://github.com/properscoring/properscoring)
