# Reliability Diagrams and Probability Calibration Diagnostics

A classifier can rank positive examples above negative ones while producing probabilities that are systematically too high or too low. **Calibration** asks whether predicted probabilities correspond to observed frequencies.

If a model assigns probability 0.8 to many cases, roughly 80% of those cases should be positive for the model to be calibrated in that region.

## Reliability diagram

1. Collect predicted probabilities on a held-out dataset.
2. Divide predictions into bins.
3. For each bin, calculate the mean predicted probability and observed positive fraction.
4. Plot observed fraction against mean prediction.

A perfectly calibrated model lies on the diagonal. Bin counts matter: a point based on 12 predictions is much less stable than one based on 12,000.

## Python example

```python
import matplotlib.pyplot as plt
from sklearn.calibration import calibration_curve
from sklearn.metrics import brier_score_loss

# y_test contains 0/1 labels; p_test contains positive-class probabilities.
fraction_positive, mean_predicted = calibration_curve(
    y_test, p_test, n_bins=10, strategy="quantile"
)

plt.plot(mean_predicted, fraction_positive, marker="o", label="Model")
plt.plot([0, 1], [0, 1], linestyle="--", label="Perfect calibration")
plt.xlabel("Mean predicted probability")
plt.ylabel("Observed positive fraction")
plt.legend()
plt.show()

print("Brier score:", brier_score_loss(y_test, p_test))
```

Quantile bins aim for similar sample counts; uniform bins use equal-width probability intervals. The choice affects the plot, so state it when reporting results.

## Calibration methods

- **Platt scaling:** fits a logistic mapping from a model score to probability.
- **Isotonic regression:** fits a non-decreasing mapping and can model more flexible distortions, but may overfit small calibration sets.
- **Temperature scaling:** commonly rescales logits with one learned temperature, especially for neural classifiers.

Fit the calibrator on data separate from the final test set. If data are grouped or temporal, preserve those boundaries when creating calibration splits.

## Metrics and interpretation

The Brier score measures mean squared probability error and reflects both calibration and discrimination. Expected calibration error (ECE) summarizes bin-level gaps, but depends on binning and can hide local errors. No single scalar replaces a reliability diagram and subgroup analysis.

## Common pitfalls

- Calibrating on the test set and reporting performance on that same set.
- Using hard class labels instead of probability scores.
- Ignoring confidence intervals for bins with few examples.
- Assuming calibration remains valid after distribution shift.
- Reporting ECE without its binning scheme.
- Treating calibration as the same objective as ranking quality.

## Practice

Train a classifier, plot its reliability diagram, apply sigmoid and isotonic calibration using a dedicated validation split, then compare Brier score, ROC-AUC, and calibration plots on an untouched test set.

## References

- [scikit-learn: Probability calibration](https://scikit-learn.org/stable/modules/calibration.html)
- Niculescu-Mizil and Caruana, *Predicting Good Probabilities with Supervised Learning* (2005).

**Key takeaway:** A probability is useful only when its meaning is trustworthy. Inspect calibration on held-out, representative data and re-check it as the environment changes.