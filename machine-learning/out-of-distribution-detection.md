# Out-of-Distribution (OOD) Detection

A supervised classifier is usually trained on examples drawn from a particular distribution. At inference time, however, it may receive inputs that differ substantially from its training data. **Out-of-distribution detection** estimates whether an input is unfamiliar enough that the system should warn, defer, or request human review.

OOD detection is related to, but not identical to, drift monitoring. Drift monitoring studies changes in a stream or population over time; OOD detection makes a decision about individual inputs or batches. Neither method can identify every unknown failure mode.

## Different kinds of shift

- **Covariate shift:** the input distribution changes, while the relationship between inputs and labels is assumed stable.
- **Label shift:** class prior probabilities change.
- **Concept drift:** the relationship between inputs and targets changes.
- **Semantic OOD:** an input belongs to a genuinely different task or class space, such as a medical model receiving an unrelated image.

These cases need different diagnostics. A high-confidence prediction is not proof that an input is in-distribution.

## Common detection scores

1. **Maximum softmax probability (MSP):** use the largest predicted class probability. Low maximum probability can indicate unfamiliarity, but neural networks can be confidently wrong.
2. **Predictive entropy:** high entropy indicates a spread-out class distribution. It measures uncertainty, not necessarily distribution membership.
3. **Energy score:** for logits z and temperature T, one common convention is E(x) = -T log(sum(exp(z_i / T))). Under this convention, lower energy is often associated with in-distribution examples; thresholds must be validated for the model.
4. **Embedding distance:** compare a representation with class-conditional or global training statistics, for example using a Mahalanobis distance. This relies on assumptions about the representation and covariance estimates.

No score is universally reliable. Use multiple diagnostics where the consequences of a missed OOD input are serious.

## Threshold selection and evaluation

Create separate validation examples that represent expected in-distribution traffic and plausible out-of-distribution cases. Select a threshold based on the operational cost of false alarms versus missed unfamiliar inputs. Do not tune the threshold on the final test set.

Useful metrics include:

- AUROC and area under the precision-recall curve for ranking detection scores.
- False positive rate at a specified true positive rate, such as FPR@95TPR.
- Detection coverage and downstream task accuracy among accepted inputs.
- Performance broken down by source, class, device, language, or other relevant slices.

A high AUROC does not automatically provide a useful operating threshold. Test the threshold under realistic class proportions and deployment conditions.

## Minimal MSP example

~~~python
import numpy as np

def max_softmax_probability(logits: np.ndarray) -> np.ndarray:
    # logits shape: (batch_size, number_of_classes)
    shifted = logits - logits.max(axis=1, keepdims=True)
    exp_logits = np.exp(shifted)
    probabilities = exp_logits / exp_logits.sum(axis=1, keepdims=True)
    return probabilities.max(axis=1)

scores = max_softmax_probability(
    np.array([[4.2, 0.3, -1.0], [0.2, 0.1, 0.0]])
)
print(scores)
~~~

This example only computes a score. A real system must fit and validate a threshold, log outcomes, and decide what happens when an input is rejected.

## Practical response policies

- Ask for a human review when an input is outside a validated operating region.
- Route to a safer fallback model or workflow when available.
- Avoid silently forcing every input into a known class.
- Record the score, model version, and non-sensitive context needed to investigate failures.
- Re-evaluate with newly observed examples; an OOD detector can itself become stale.

## Common pitfalls

- Treating low softmax confidence as a complete OOD solution.
- Testing only synthetic noise rather than realistic unfamiliar inputs.
- Reporting AUROC without choosing an operating threshold.
- Forgetting that an OOD detector may fail on a new type of shift.
- Using test data to tune thresholds or detection features.

## Practice

Train a small image classifier, then compare MSP and entropy on held-out in-distribution images and a deliberately different image collection. Plot score distributions, compute AUROC and FPR@95TPR, and discuss which mistakes would be most costly in the intended application.

## References

- [Hendrycks and Gimpel: A Baseline for Detecting Misclassified and Out-of-Distribution Examples](https://arxiv.org/abs/1610.02136)
- [Liu et al.: Energy-based Out-of-distribution Detection](https://arxiv.org/abs/2010.03759)
- [scikit-learn: ROC and AUC metrics](https://scikit-learn.org/stable/modules/model_evaluation.html)

**Key takeaway:** OOD detection is a risk signal, not a guarantee. Validate scores and thresholds on realistic shifts, then define an explicit safe response for rejected inputs.
