# Density-Ratio Estimation for Covariate Shift

## Why it matters

A model may be trained on a source distribution but deployed where feature frequencies change. Under covariate shift, p_train(y|x) is assumed stable while p(x) changes. Importance weighting can adapt some training objectives without requiring target labels for every example.

## Core idea

Define w(x) = p_target(x) / p_source(x). The target risk is estimated by E_source[w(X) L(f(X),Y)]. Since the densities are rarely known, estimate their ratio. A practical classifier trick combines source and target examples, labels source=0 and target=1, and fits a probabilistic domain classifier. With balanced domain sampling, q(domain=1|x) gives w(x)=q/(1-q). If sampling priors differ, correct by the prior odds.

## Practical workflow

1. Keep a held-out source validation set and an unlabeled target sample.
2. Train a domain classifier with cross-validation.
3. Convert out-of-fold domain probabilities to clipped importance weights.
4. Refit or reevaluate the predictive model using weighted losses.
5. Report effective sample size: (sum w)^2 / sum(w^2), alongside unweighted metrics.

## Python sketch

    import numpy as np
    from sklearn.linear_model import LogisticRegression
    from sklearn.model_selection import cross_val_predict

    X_domain = np.vstack([X_source, X_target])
    domain = np.r_[np.zeros(len(X_source)), np.ones(len(X_target))]
    p = cross_val_predict(LogisticRegression(max_iter=1000), X_domain,
                          domain, method='predict_proba', cv=5)[:, 1]
    p_source = p[:len(X_source)]
    weights = np.clip(p_source / np.clip(1-p_source, 1e-3, None), 0.1, 10)
    ess = weights.sum() ** 2 / np.square(weights).sum()
    print('effective sample size:', ess)

The sketch assumes balanced domain sampling. Adjust the odds if source and target samples were deliberately rebalanced. Use out-of-fold probabilities to reduce overfitting.

## Assumptions and pitfalls

- If p(y|x) changes, covariate-shift weighting alone is insufficient.
- Poor domain-probability calibration creates unstable weights.
- Large weights increase variance; clipping introduces bias, so report sensitivity to clipping thresholds.
- A low effective sample size signals weak overlap between source and target distributions.
- Do not use target labels to estimate weights in an unsupervised adaptation setup.
- Domain classifiers can exploit collection artifacts; inspect the shift signal.

## Further reading

- Sugiyama et al., Covariate Shift Adaptation by Importance Weighting.
- Gretton et al., Covariate Shift by Kernel Mean Matching.
