# Decision Curve Analysis and Net Benefit

Decision curve analysis evaluates whether a prediction model improves decisions across clinically or operationally meaningful thresholds. Discrimination metrics such as AUC do not encode the relative consequences of false positives and false negatives.

## Net benefit

At threshold probability p_t, a common definition is:

`NB = TP/N - (FP/N) * (p_t / (1-p_t))`

The threshold expresses the relative harm of an unnecessary action versus a missed event. It is a decision preference, not a parameter to tune for the best-looking curve.

## Workflow

1. Define the action triggered by a positive prediction.
2. Choose a defensible threshold range with domain experts.
3. Calculate model net benefit at each threshold.
4. Compare with treat-all and treat-none strategies.
5. Validate on an independent population and assess calibration.

## Python sketch

```python
import numpy as np

def net_benefit(y_true, probability, threshold):
    y = np.asarray(y_true).astype(bool)
    predicted = np.asarray(probability) >= threshold
    tp = np.sum(predicted & y)
    fp = np.sum(predicted & ~y)
    n = len(y)
    weight = threshold / (1 - threshold)
    return tp / n - (fp / n) * weight
```

Use thresholds strictly between zero and one. Labels and predictions must refer to the same held-out cohort.

## Interpretation and pitfalls

A positive net benefit relative to treat-none is not enough; compare against treat-all and current practice. DCA is sensitive to calibration and prevalence. Threshold preferences do not automatically transport between populations. In high-impact settings, DCA complements rather than replaces prospective, fairness and safety evaluation.

## Further reading

- Vickers and Elkin, *Decision Curve Analysis: A Novel Method for Evaluating Prediction Models* (2006): https://doi.org/10.1177/0272989X06295361
