# Corruption Testing for Model Robustness

A model can perform well on a clean benchmark and fail when inputs are noisy, incomplete, compressed, or slightly transformed. Corruption testing evaluates how gracefully performance degrades under realistic input changes.

## Threat model first

Define the deployment conditions before selecting corruptions. Examples include camera blur, low light, sensor noise, missing tabular fields, OCR errors, speech background noise, and malformed text. Separate accidental corruption from adversarial manipulation; they require different tests and defenses.

## Build a corruption suite

1. Preserve an untouched clean test set.
2. Select corruption families based on the product's input pipeline.
3. Define severity levels and deterministic seeds.
4. Apply transformations without changing labels where the task semantics remain valid.
5. Evaluate each corruption independently and in combinations that occur in production.

For image classification, examples include Gaussian noise, blur, brightness shifts, and compression artifacts. For tabular models, test missingness, out-of-range values, stale features, and category drift.

## Metrics

- Clean accuracy/F1 or task-specific quality.
- Corrupted performance by corruption type and severity.
- Relative degradation: (clean score - corrupted score) / clean score for higher-is-better metrics.
- Worst-group or worst-corruption performance.
- Calibration and abstention quality under corruption.

Do not average away a catastrophic failure on a high-impact input condition.

## Experimental hygiene

- Keep transformations label-preserving; document cases where they are not.
- Do not tune on the final robustness test suite and then report it as untouched.
- Compare models on identical samples and corruption seeds.
- Include confidence intervals or repeated runs where randomness matters.
- Log library versions and preprocessing order.

## Mitigation options

Data augmentation, denoising, missing-value handling, robust objectives, test-time quality checks, and human fallback can help. Each mitigation should be tested against the same suite; augmentation can improve one corruption while harming clean accuracy or another condition.

## Practice

Create a small image corruption benchmark with three severity levels. Plot clean and corrupted accuracy, then inspect examples where predictions flip. Repeat the exercise for a tabular dataset by injecting realistic missingness and stale values.

## References

- [ImageNet-C benchmark paper](https://arxiv.org/abs/1903.12261)
- [RobustBench](https://robustbench.github.io/)

**Key takeaway:** Robustness is conditional on the corruption model. Test the failures your deployment can actually encounter and report per-condition degradation, not only one aggregate score.
