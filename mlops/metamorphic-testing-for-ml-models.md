# Metamorphic Testing for Machine Learning Models

Traditional software tests often have a known expected output for a given input. For many ML systems, the exact correct prediction is unavailable for every possible input. **Metamorphic testing** addresses this oracle problem by checking relationships that should hold between predictions when inputs are transformed in a controlled way.

The test does not claim to know the correct answer for every example. It checks whether the model behaves consistently with a justified property.

## The basic idea

Let f be a model and T be an input transformation. A metamorphic relation specifies how the output should change:

\[
R(f(x), f(T(x)))
\]

For an invariant transformation, the prediction should remain approximately the same:

\[
f(T(x))\approx f(x)
\]

For an equivariant transformation, the output should change in a predictable way. For example, if an image is translated, a segmentation mask may be expected to translate correspondingly.

## Examples by task

| Task | Possible transformation | Expected relation |
|---|---|---|
| Sentiment classification | Add harmless whitespace | Class probabilities should remain close |
| Tabular risk model | Convert a feature between equivalent units | Prediction should remain unchanged after consistent conversion |
| Image classification | Small brightness change within a valid range | Class should usually remain stable |
| Object detection | Resize an image and map boxes back | Box coordinates should transform consistently |
| Translation | Apply a meaning-preserving formatting change | Meaning of the output should remain equivalent |

These are hypotheses, not universal truths. A color change is not harmless for a color-recognition task, and a text edit can change sentiment. Define transformations from task semantics and domain expertise.

## A simple invariance test

~~~python
import numpy as np

def assert_probability_invariance(model, original, transformed, atol=0.03):
    p_original = model.predict_proba(original)
    p_transformed = model.predict_proba(transformed)

    if p_original.shape != p_transformed.shape:
        raise AssertionError("Prediction shapes differ")

    difference = np.max(np.abs(p_original - p_transformed))
    if difference > atol:
        raise AssertionError(
            f"Metamorphic relation failed: max difference={difference:.4f}"
        )

    return difference
~~~

The tolerance is task-specific. If predictions are stochastic, control randomness where possible and compare distributions or repeated-run summaries rather than requiring exact equality.

## Build a useful test suite

1. Write down the property the model should satisfy.
2. Define transformations that preserve the relevant meaning.
3. State whether the expected relation is invariance, equivariance, monotonicity, or another rule.
4. Choose a tolerance based on measurement noise and application risk.
5. Apply transformations to representative examples and important edge cases.
6. Record failures with input provenance and model version.
7. Review whether the transformation itself was valid before blaming the model.

Metamorphic tests complement ordinary unit tests, golden examples, human review, and offline evaluation. They do not replace a labeled test set.

## Common pitfalls

- Assuming a transformation is semantics-preserving when it is not.
- Choosing a tolerance after seeing which value makes the model pass.
- Testing only average behavior and hiding failures in rare subgroups.
- Applying image transformations without updating coordinates or masks.
- Ignoring randomness, batch effects, and nondeterministic inference.
- Treating a passing metamorphic test as proof of fairness or factual correctness.

## Practice

Build a small tabular classifier. Create an equivalent dataset where a distance feature is converted from meters to centimeters and the preprocessing pipeline is updated consistently. Predictions should match. Then deliberately omit the conversion in preprocessing and verify that the test catches the bug.

## References

- [Metamorphic Testing: A Review of Challenges and Opportunities](https://doi.org/10.1109/TSE.2016.2532875)
- [DeepTest: Automated Testing of Deep-Neural-Network-driven Autonomous Cars](https://arxiv.org/abs/1708.08559)

**Key takeaway:** Metamorphic testing checks justified relationships between predictions when exact labels are unavailable. The quality of the test depends on defining transformations that truly preserve or predict task meaning.
