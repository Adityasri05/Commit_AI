# Conformal Prediction for Reliable Uncertainty Sets

Conformal prediction wraps a trained model with a procedure that produces prediction sets or intervals with a finite-sample coverage guarantee under exchangeability (often approximated by i.i.d. sampling). Instead of promising that every individual prediction is correct, it controls the long-run fraction of examples whose true target is excluded.

## Core idea

1. Train a base predictor using a training split.
2. Use a separate calibration split to compute nonconformity scores.
3. Choose a score quantile using the desired miscoverage level alpha.
4. At inference, include labels or values whose score passes the calibrated threshold.

For classification, a simple score is 1 minus the predicted probability assigned to the true class. For regression, an absolute residual is a common score.

## Split conformal regression

Given calibration residuals r_i = |y_i - f(x_i)|, sort them and choose the appropriate finite-sample quantile. Return [f(x) - q, f(x) + q]. The quantile index uses a ceiling adjustment based on (n + 1)(1 - alpha); do not simply use a default interpolated percentile without checking the finite-sample convention.

## Variants

- **Classification sets:** May return multiple labels when the model is uncertain.
- **Adaptive prediction sets:** Use cumulative probability mass to form efficient class sets.
- **Mondrian conformal:** Calibrate within groups to target group-conditional coverage when sample sizes permit.
- **Conformalized quantile regression:** Calibrate intervals built from lower and upper quantile models.

## Assumptions and limitations

- The standard marginal coverage guarantee relies on exchangeability between calibration and future examples.
- Coverage is marginal, not automatically guaranteed for each subgroup or individual.
- Distribution shift can invalidate the guarantee.
- Small calibration sets create coarse quantiles and wider intervals.
- Coverage does not imply narrow or useful prediction sets.

## Practical checklist

- Keep calibration data separate from model fitting and tuning.
- Choose alpha before inspecting test outcomes.
- Report empirical coverage and average set/interval size.
- Evaluate coverage by important slices as a diagnostic.
- Recalibrate when the data-generating process changes, while stating the new assumptions.

## Practice

Train a regression model, reserve a calibration split, and compare 90% conformal intervals with the model's raw uncertainty estimates. Measure coverage and mean interval width on an untouched test set.

## References

- [MAPIE documentation](https://mapie.readthedocs.io/)
- [Conformal Prediction: A Gentle Introduction](https://arxiv.org/abs/2107.07511)

**Key takeaway:** Conformal prediction turns calibration examples into prediction sets with a clear coverage target, but the guarantee depends on exchangeability and must be monitored under shift.
