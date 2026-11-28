# Selective Classification and Abstention

A classifier is often expected to predict for every input. In high-impact or low-confidence situations, a safer system may defer the decision to a person or another process. Selective classification formalizes this option.

The model returns either a prediction or an abstention signal. The goal is to understand the trade-off between how often the system answers and how often its accepted answers are wrong.

## Coverage and selective risk

Let g(x) be the prediction and h(x) be a selection function:

    h(x) = 1  -> accept the prediction
    h(x) = 0  -> abstain or defer

Coverage is the fraction of examples accepted:

    Coverage = E[h(X)]

Selective risk is expected loss among accepted examples:

    Risk = E[h(X) * loss(g(X), Y)] / E[h(X)]

As the acceptance threshold becomes stricter, coverage usually falls and selective risk may improve. This is not a guarantee: a poorly calibrated score may reject useful examples and accept dangerous errors.

## Confidence-based selection

For a classifier that returns class probabilities, a simple score is the maximum predicted probability:

    confidence(x) = max_k p(y=k | x)

Accept if confidence exceeds a threshold. This baseline is easy to implement, but confidence may be miscalibrated and differ across classes or subgroups.

~~~python
import numpy as np

probabilities = model.predict_proba(X_test)
predictions = probabilities.argmax(axis=1)
confidence = probabilities.max(axis=1)

threshold = 0.80
accepted = confidence >= threshold

coverage = accepted.mean()
selective_accuracy = (
    (predictions[accepted] == y_test[accepted]).mean()
    if accepted.any() else float("nan")
)
print("Coverage:", coverage)
print("Accuracy among accepted:", selective_accuracy)
~~~

Choose the threshold on validation data, not on the final test set. If errors have different costs, use a task-specific loss instead of accuracy.

## Risk-coverage curves

Evaluate many thresholds and plot selective risk against coverage. Report risk at operationally meaningful coverage levels, coverage at a required risk level, area under the risk-coverage curve with its convention documented, class-wise and subgroup-wise coverage and risk, and how often and how long human review takes.

A system with low average risk but near-zero coverage may not be useful. A system with high coverage but poor risk may not be safe.

## Beyond maximum probability

Selection can use entropy, margin between top class scores, ensemble disagreement, conformal prediction-set size, learned selection functions, or domain-specific out-of-distribution signals. Do not assume one uncertainty score detects every unfamiliar input.

## Human deferral is a system design problem

A deferral path needs a clear reason and reviewer context, a queue and service-level target, a way to record the final human decision, monitoring for reviewer overload, and a fallback when no reviewer is available. Human review is not automatically correct or unbiased.

## Common pitfalls

- Tuning the threshold on test labels.
- Reporting accuracy without coverage.
- Treating confidence as guaranteed correctness.
- Hiding subgroup gaps behind one aggregate number.
- Deferring so many cases that the workflow becomes unusable.
- Treating abstention as a substitute for fixing systematic model errors.

## Practice

Train a classifier, calibrate its probabilities on a validation set, and compare maximum-probability and entropy-based selection. Plot risk-coverage curves and inspect coverage for each class.

## References

- [SelectiveNet: A Deep Neural Network with an Integrated Reject Option](https://arxiv.org/abs/1901.09192)
- [MAPIE documentation](https://mapie.readthedocs.io/)

**Key takeaway:** Abstention makes uncertainty actionable. Always report both accepted-case quality and the fraction of cases the system can safely handle.