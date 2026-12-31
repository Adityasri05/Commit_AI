# Progress Reward Shaping for GUI Agents

A GUI agent interacts with an application through screenshots, clicks, typing, scrolling, and other actions. Many tasks provide only a final success signal, so an agent may perform dozens of actions before learning whether it made progress.

Progress reward shaping supplies intermediate feedback while keeping the true task objective intact.

## Sparse versus shaped rewards

A sparse reward might be:

`R_terminal = 1 if task succeeds, otherwise 0`

A shaped reward adds signals for meaningful intermediate states, such as a form being completed or the correct page being reached. A naive reward can be gamed: an agent may repeatedly click a button that earns points without completing the task.

Potential-based shaping has the form:

`F(s, a, s') = γ Φ(s') - Φ(s)`

where Φ estimates state potential and γ is the discount factor. Under standard assumptions, this form preserves the optimal policy of the underlying discounted Markov decision process. Arbitrary progress bonuses do not automatically have that guarantee.

## Designing progress signals

Prefer state-based evidence over raw action counts: a required field contains the correct value, the expected page is visible, a submitted record appears in application state, or a required confirmation is observed. Use independent postcondition checks where possible. A screenshot classifier or language-model judge can be wrong, so critical actions should be verified against application state or deterministic test oracles.

## Training and evaluation

Separate training rewards from benchmark success criteria. Evaluate on held-out tasks and application layouts. Report end-to-end success, milestone completion, invalid or redundant actions, recovery after errors, time, action count, and token cost. Compare sparse reward, hand-designed shaping, and learned progress signals with the same environment and compute budget.

## Example

For “create a calendar event and invite two people,” milestones might be: editor opened, title and time entered, both invitees added, event saved, and final event verified. Do not award the final milestone merely because Save was clicked; verify that the event exists and contains the intended invitees.

## Common pitfalls

- Rewarding clicks instead of verified state changes.
- Using the same model as actor and uncalibrated judge.
- Leaking held-out task details into reward construction.
- Ignoring accessibility or alternate UI paths.
- Reporting milestone progress as task completion.

## Practice

Build a small browser-like mock environment with three tasks. Define deterministic state predicates for milestones, train or script a simple policy with and without shaping, and compare success, redundant actions, and recovery on unseen layouts.

## Further reading

- [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html)
- [MiniWoB++ benchmark](https://miniwob.farama.org/)
- [WebArena benchmark](https://webarena.dev/)

**Key takeaway:** Intermediate rewards should measure verified progress toward the real goal, not activity that merely looks productive.