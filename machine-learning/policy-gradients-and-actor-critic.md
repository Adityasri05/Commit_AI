# Policy Gradients and Actor-Critic Methods

Q-learning learns action values and then derives a policy. Policy-gradient methods instead optimize a parameterized policy directly. They are useful when actions are continuous, when a stochastic policy is desirable, or when selecting the best action from a value table is impractical.

## The policy objective

A policy is written as pi_theta(a | s): a probability distribution over actions given state s. The objective is to maximize expected discounted return:

    J(theta) = E_tau~pi_theta [ sum_t gamma^t r_t ]

The policy-gradient theorem gives a gradient that can be estimated from sampled trajectories:

    grad J(theta) = E [ grad_theta log pi_theta(a_t | s_t) * Q^pi(s_t, a_t) ]

The log-probability term increases the likelihood of actions associated with higher returns. In practice, use an advantage estimate rather than raw return to reduce variance.

## REINFORCE

REINFORCE is a Monte Carlo policy-gradient algorithm:

1. Run a complete episode using the current stochastic policy.
2. Compute the return G_t from each time step.
3. Update policy parameters in the direction of log-probability times return.
4. Repeat with new episodes.

A baseline b(s_t), often a learned value function, can be subtracted without changing the expected policy gradient:

    grad J(theta) ~= grad log pi_theta(a_t | s_t) * (G_t - b(s_t))

The difference is an advantage estimate. A value baseline can reduce variance, but a poor baseline may still make optimization noisy.

## Actor-critic

Actor-critic methods learn two components:

- Actor: the policy pi_theta(a | s), which chooses actions.
- Critic: a value function V_phi(s) or Q_phi(s,a), which estimates expected future return.

A one-step temporal-difference advantage is:

    delta_t = r_t + gamma * V_phi(s_(t+1)) - V_phi(s_t)

For a terminal transition, the bootstrap value is zero. The actor is updated using the advantage; the critic is trained to reduce value-prediction error.

Generalized Advantage Estimation (GAE) combines multiple temporal-difference errors:

    A_t^GAE(lambda) = sum_(l=0)^infinity (gamma * lambda)^l * delta_(t+l)

Lambda trades bias against variance. It is not a magic constant; compare learning stability and return across several seeds.

## Minimal PyTorch-style update

~~~python
# log_probs: log pi_theta(a_t | s_t), one value per step
# advantages: detached estimates from the critic or returns
# values: critic predictions; returns: value targets

policy_loss = -(log_probs * advantages.detach()).mean()
value_loss = ((values - returns.detach()) ** 2).mean()
entropy_bonus = entropy.mean()

loss = policy_loss + value_coef * value_loss - entropy_coef * entropy_bonus
optimizer.zero_grad()
loss.backward()
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=0.5)
optimizer.step()
~~~

This is a loss pattern, not a complete training loop. Ensure tensors are aligned by time step, terminal masks are correct, and the critic target is detached from the actor update.

## On-policy versus off-policy

REINFORCE and PPO-style updates commonly use recent samples from the policy being optimized. Reusing data from a different behavior policy requires importance corrections and careful handling of distribution shift. Do not assume an old replay buffer is automatically valid for an on-policy objective.

## Practical evaluation

- Compare against random and simple heuristic policies.
- Track episode return, episode length, entropy, and value loss.
- Evaluate without exploration bonuses or training-time noise where appropriate.
- Use multiple random seeds and report variability.
- Check that action bounds and reward scaling match the environment.
- Separate true termination from time-limit truncation when computing bootstrap targets.

## Common pitfalls

- A high-variance return estimate can make updates unstable.
- Entropy that collapses too early can eliminate useful exploration.
- Incorrect terminal masks can bootstrap beyond an episode.
- A critic that is poorly fitted can produce misleading advantages.
- Reward scaling and normalization can change optimization behavior.

## Practice

Train a small actor-critic agent on a Gymnasium environment. Compare it with tabular Q-learning where both are applicable. Plot average return across at least five seeds and discuss sample efficiency, variance, and action-space constraints.

## References

- [Sutton and Barto, Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html)
- [OpenAI Spinning Up: Policy Optimization](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)
- [Gymnasium documentation](https://gymnasium.farama.org/)

**Key takeaway:** Policy gradients optimize the decision rule itself. Actor-critic methods make that optimization more practical by learning a value baseline alongside the policy.