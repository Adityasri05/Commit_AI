# Deep Q-Networks: Replay Buffers and Target Networks

A Deep Q-Network (DQN) uses a neural network to approximate the action-value function Q(s, a). Two practical techniques improve stability: **experience replay** and a **target network**.

## Why ordinary online updates are unstable

Consecutive environment transitions are correlated. Training directly on each new transition can produce correlated gradient updates. Also, the target Q-value depends on the same network being updated, creating a moving target.

## Experience replay

Store transitions (state, action, reward, next_state, done) in a bounded replay buffer. Sample random mini-batches to reduce temporal correlation and reuse past experience.

```python
from collections import deque
import random

class ReplayBuffer:
    def __init__(self, capacity):
        self.items = deque(maxlen=capacity)

    def add(self, transition):
        self.items.append(transition)

    def sample(self, batch_size):
        return random.sample(self.items, batch_size)

    def __len__(self):
        return len(self.items)
```

For large observations, store compact arrays or references rather than many duplicated Python objects. Prioritized replay samples transitions by estimated learning value and uses importance-sampling corrections to reduce bias.

## Target network

Maintain an online network Qθ and target network Qθ⁻. The target network is updated less frequently or by a slow moving average. A common DQN target is:

    y = r + γ (1 - done) max_a' Qθ⁻(s', a')

The loss compares Qθ(s,a) with y. Compute targets without gradients.

## Training update sketch

```python
import torch
import torch.nn.functional as F

q_values = online_net(states).gather(
    1, actions.long().unsqueeze(1)
).squeeze(1)

with torch.no_grad():
    next_values = target_net(next_states).max(dim=1).values
    targets = rewards + gamma * (1.0 - dones.float()) * next_values

loss = F.smooth_l1_loss(q_values, targets)
optimizer.zero_grad()
loss.backward()
torch.nn.utils.clip_grad_norm_(online_net.parameters(), 10.0)
optimizer.step()
```

This assumes tensors are on the correct device and terminal transitions are encoded consistently. Time-limit truncation may need separate treatment from true terminal states.

## Target updates

A hard update copies online weights every fixed number of environment steps. A soft update interpolates target parameters toward online parameters. The schedule affects stability and learning speed.

## Common pitfalls

- Sampling before the buffer contains enough transitions.
- Forgetting to disable gradients for target computation.
- Treating time-limit truncation as terminal without considering task semantics.
- Updating the target network too often or too rarely.
- Confusing environment steps with gradient steps.
- Ignoring reward scaling and exploration.

## Practice

Train DQN on a small Gymnasium environment. Compare no replay, replay only, and replay plus target network. Track return and variance across multiple random seeds.

## References

- Mnih et al., *Human-level control through deep reinforcement learning* (2015): https://www.nature.com/articles/nature14236
- [Gymnasium documentation](https://gymnasium.farama.org/)

**Key takeaway:** Replay reduces sample correlation and improves reuse; a target network stabilizes bootstrapped targets. Both are foundational DQN engineering techniques.