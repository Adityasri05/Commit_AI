# Leakage-Safe Target Encoding

Target encoding replaces a category with a statistic of its target. For binary classification this may be the category's positive rate; for regression, its mean target. It is useful for high-cardinality features such as merchant IDs or product codes.

## Smoothed estimate

For category c with count n, category mean y-bar, global mean mu, and smoothing strength alpha:

TE(c) = (n * y-bar + alpha * mu) / (n + alpha)

Smoothing shrinks rare categories toward the global prior.

## The leakage trap

If a training row contributes its own target to its encoded feature, the model can partially memorize the answer. A singleton category can encode that row's exact label. Using validation or test targets to calculate mappings is also leakage.

## Safe workflow

1. Split data before learning any target statistics.
2. Create out-of-fold (OOF) encodings for training rows: calculate each fold's mapping using only the other folds.
3. Fit the final mapping on the complete training set.
4. Transform validation, test, and production rows with that mapping.
5. Map unseen categories to a prior such as the training global mean.
6. For temporal data, use past-only or expanding-window encodings rather than random folds.

A scikit-learn TargetEncoder with cross-fitting can implement this pattern. Put it inside the model pipeline so each cross-validation fold refits the encoder independently. Check the installed version's API and defaults.

## Practical checks

- Compare against one-hot encoding and a regularized baseline.
- Inspect rare-category counts and unseen-category frequency.
- Test the behavior for missing values and new categories.
- Keep all learned statistics inside the training fold.
- Do not assume target encoding is automatically better for every model.

## Interview takeaway

Target encoding is a supervised transformation. Training rows need cross-fitted encodings, and all held-out data must be transformed using mappings learned only from permitted training labels.

Reference: https://scikit-learn.org/stable/modules/preprocessing.html
