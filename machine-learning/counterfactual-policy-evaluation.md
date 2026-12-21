# Counterfactual Policy Evaluation for Decision Systems

A predictive model estimates outcomes. A **policy** uses predictions or context to choose actions. Before deploying a new policy, teams often need to estimate how it would have performed using historical data, without actually exposing users to it.

This is the goal of off-policy or counterfactual policy evaluation (OPE). It is common in recommendation, ranking, advertising, and contextual decision systems.

## Logged bandit data

A basic logged dataset contains context x, action a chosen by the behavior policy, observed reward r, and the behavior probability μ(a|x). The target policy π(a|x) is the policy we want to evaluate.

The central challenge is that we observe reward only for the action actually taken. We do not know what reward the same context would have produced under every alternative action.

## Inverse propensity scoring

For logged observations (xᵢ, aᵢ, rᵢ), the IPS estimator is:

    V_hat_IPS = (1/n) Σ [π(aᵢ|xᵢ) / μ(aᵢ|xᵢ)] rᵢ

The ratio reweights observations so actions that the target policy would choose more often receive more influence.

A basic implementation:

```python
import numpy as np

def ips_value(rewards, actions, contexts, behavior_prob, target_prob):
    weights = np.array([
        target_prob(x, a) / max(behavior_prob[i], 1e-12)
        for i, (x, a) in enumerate(zip(contexts, actions))
    ])
    return np.mean(weights * np.asarray(rewards))
```

This sketch assumes probabilities are correctly logged and strictly positive for actions the target policy may choose. Production code should validate probabilities, handle numerical stability, and report uncertainty.

## Self-normalized IPS

Large importance weights can make IPS high variance. A self-normalized estimator divides the weighted reward sum by the sum of weights:

    V_hat_SNIPS = Σ wᵢ rᵢ / Σ wᵢ

This often reduces variance but introduces finite-sample bias. Weight clipping is another variance-control technique; it also changes the estimator and can introduce bias.

## Doubly robust estimation

A doubly robust estimator combines propensity weighting with a reward model q(x,a). Intuitively, the reward model predicts outcomes, while importance weights correct residual errors on actions observed in the logs.

It can remain consistent if either the propensity model or the reward model is correctly specified, under the estimator's assumptions. It does not remove the need for support overlap or trustworthy logging.

## Critical assumptions

- **Consistency:** the logged action and reward correspond to the intervention being evaluated.
- **Positivity / overlap:** actions chosen by the target policy have non-zero probability under the behavior policy for relevant contexts.
- **Correct logging:** action probabilities are recorded accurately.
- **No problematic interference:** one unit's action does not invalidate another unit's potential outcome, unless explicitly modeled.
- **Stable environment:** major changes between logging and deployment are accounted for.

## Diagnostics

Always inspect the distribution of importance weights, effective sample size, support violations, and estimates across important user or context segments. A very small effective sample size means a nominally large log may contain little information for the target policy.

## Practice

Simulate a two-action contextual bandit. Log actions from a stochastic behavior policy, then compare IPS, SNIPS, and a doubly robust estimate against the true value of a known target policy. Make the behavior policy increasingly deterministic and observe how overlap and variance deteriorate.

## References

- [Doubly Robust Policy Evaluation and Learning](https://arxiv.org/abs/1103.4601)
- [Open Bandit Pipeline](https://github.com/st-tech/zr-obp)
- [Off-Policy Evaluation for Contextual Bandits](https://arxiv.org/abs/1003.5956)

**Key takeaway:** Offline policy evaluation is only as credible as its logging, overlap, and assumptions. Report uncertainty and support diagnostics—not just one estimated reward.