# Isotonic Regression for Probability Calibration

Isotonic regression fits a non-decreasing function without assuming it is linear. In classification, it can map a model's raw scores to probabilities that better match observed event frequencies.

## 1. Why calibrate?

A classifier can rank examples correctly but produce overconfident probabilities. If examples assigned probability 0.8 are positive only 0.55 of the time, the scores are poorly calibrated.

Calibration matters for risk thresholds, human review queues, expected-cost decisions, and probability-based planning.

## 2. Isotonic objective

Given scores \(s_i\) and binary outcomes \(y_i\), isotonic regression solves:

\[
\min_{f}\sum_i (y_i-f(s_i))^2
\quad\text{subject to }s_i\le s_j\Rightarrow f(s_i)\le f(s_j).
\]

The fitted function is a monotone step function. The pool-adjacent-violators algorithm efficiently merges neighboring blocks that violate monotonicity.

## 3. Scikit-learn example

```python
from sklearn.isotonic import IsotonicRegression
from sklearn.metrics import brier_score_loss
import numpy as np

scores = np.array([.12, .18, .25, .40, .55, .62, .78, .91])
labels = np.array([0, 0, 1, 0, 1, 1, 1, 1])

calibrator = IsotonicRegression(out_of_bounds="clip")
calibrator.fit(scores, labels)  # use a dedicated calibration split
calibrated = calibrator.predict(scores)
print("Brier:", brier_score_loss(labels, calibrated))
```

In a real workflow, fit the base model on training data, obtain scores on a separate calibration set, fit the calibrator there, and evaluate once on untouched test data.

## 4. Isotonic vs Platt scaling

- **Isotonic:** flexible, non-parametric; can fit complex monotone mappings but needs more calibration examples.
- **Platt/sigmoid:** lower variance with limited data, but assumes a sigmoid-shaped mapping.

Use cross-validation or a dedicated calibration split carefully; never calibrate on the final test set.

## 5. Diagnostics and pitfalls

- Inspect reliability diagrams and Brier/log loss, not accuracy alone.
- Calibration can differ across subgroups and over time.
- Isotonic predictions are piecewise constant and may overfit small samples.
- Calibration does not improve ranking when the mapping is strictly monotone; it improves probability interpretation.

## References

- Scikit-learn calibration guide: https://scikit-learn.org/stable/modules/calibration.html
- Zadrozny & Elkan, *Transforming Classifier Scores into Accurate Multiclass Probability Estimates* (2002): https://doi.org/10.1145/775047.775151

**Exercise:** compare sigmoid and isotonic calibration on an imbalanced dataset using reliability diagrams and Brier score.
