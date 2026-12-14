# Contextual Bandits and Thompson Sampling

## Why this matters

A contextual bandit chooses one action for each observed context, receives feedback for the chosen action, and learns while operating. It is useful for recommendation placement, notification selection, adaptive interfaces, and online experimentation when feedback is delayed or only the selected option is observed.

Unlike full reinforcement learning, a basic bandit does not model long action sequences or long-term state transitions. It optimizes immediate expected reward.

## Problem formulation

At round \(t\), the system observes context \(x_t\), selects action \(a_t\), and observes reward \(r_t\) only for that action. The policy should balance:

- **Exploration:** try uncertain actions to learn their value.
- **Exploitation:** choose actions with strong estimated reward.

A contextual linear model can represent expected reward as \(E[r\mid x,a]=x^T\theta_a\). This is an assumption, not a guarantee; nonlinear reward relationships need richer models.

## Thompson sampling intuition

Maintain a posterior distribution over each action's reward parameters. At each round:

1. Sample parameters from each action's posterior.
2. Predict reward for the current context using those samples.
3. Select the action with the highest sampled prediction.
4. Observe reward and update only the selected action's posterior.

Sampling naturally explores actions with uncertain estimates while favoring actions with high expected reward.

For a simple Bernoulli action, maintain Beta parameters \((\alpha_a,\beta_a)\). Sample \(p_a\sim Beta(\alpha_a,\beta_a)\), choose the largest sample, then increment \(\alpha_a\) after success or \(\beta_a\) after failure. This simple version ignores context; contextual variants maintain posterior distributions over model parameters.

## Minimal non-contextual baseline

```python
import numpy as np

alpha = np.ones(3)  # successes + prior
beta = np.ones(3)   # failures + prior

def choose_action(rng=np.random.default_rng()):
    return int(np.argmax(rng.beta(alpha, beta)))

def update(action: int, reward: int) -> None:
    if reward not in (0, 1):
        raise ValueError("Bernoulli reward must be 0 or 1")
    alpha[action] += reward
    beta[action] += 1 - reward
```

This is a reproducible starting point, not a contextual policy. For contextual work, log the context, available actions, selected action, policy version, and reward.

## Evaluation and pitfalls

- Compare against a safe baseline and use randomized exploration where ethically acceptable.
- Offline replay is biased when the historical policy rarely selected an action. Use logged action propensities and an appropriate off-policy estimator.
- Monitor reward by context segment; aggregate gains can hide harm to a subgroup.
- Guard against delayed, missing, duplicated, or manipulated feedback.
- Define safety constraints and a rollback policy before online deployment.

## Practice

Simulate three Bernoulli arms with different reward rates. Plot cumulative reward and cumulative regret across multiple random seeds. Then explain why one run is not enough to compare policies.

## References

- [Agrawal & Goyal, Thompson Sampling for Contextual Bandits](https://arxiv.org/abs/1209.3353)
- [Vowpal Wabbit contextual bandit documentation](https://vowpalwabbit.org/docs/vowpal_wabbit/python/latest/tutorials/python_Contextual_bandits_and_Vowpal_Wabbit.html)
