# Positive-Unlabeled Learning

Positive-unlabeled (PU) learning addresses classification where only some positive examples are labelled and the remaining pool mixes hidden positives with true negatives. It appears in fraud review, medical screening, content moderation, and implicit-feedback systems.

## Why it matters

Treating every unlabelled row as negative creates false negatives. Let P be labelled positives drawn from p(x|y=1), U be the unlabelled marginal distribution, and pi=P(y=1) the positive class prior. PU learning estimates a decision function without pretending U is a clean negative sample.

## Main approaches

- **Two-step heuristics:** identify reliable negatives, then train a standard classifier. Simple, but quality depends on the heuristic.
- **Class-prior estimation:** estimate the positive fraction in U before fitting a PU objective.
- **Risk-based PU:** estimate positive and negative risk from P and U. Non-negative PU methods constrain the estimated risk to avoid unstable negative values.
- **Propensity-aware methods:** model the probability that a positive gets labelled when the review process is biased by observed features.

## Practical workflow

1. Document how positives become labelled. Is selection random or driven by suspicious signals?
2. Split by entity and time to prevent leakage.
3. Estimate the class prior and run sensitivity analysis.
4. Compare a baseline with a PU-specific objective.
5. Evaluate on an independently collected, representative audit set.
6. Report precision/recall at operational thresholds and inspect calibration.

## Assumptions and pitfalls

SCAR assumes every positive has the same labelling probability; this is often unrealistic. SAR allows labelling probability to depend on observed features. Prior-estimation error can dominate model quality. Metrics on biased observed labels may measure the labelling policy rather than true detection. Never use post-investigation outcomes as prediction-time features.

## Interview distinction

PU learning is not simply ordinary semi-supervised learning with missing labels. Its structure is asymmetric: the labelled subset contains positives, while the unlabelled subset contains both classes.

Further reading: Elkan & Noto (2008), Learning Classifiers from Only Positive and Unlabeled Data; Kiryo et al. (NeurIPS 2017), Non-Negative PU Learning.
