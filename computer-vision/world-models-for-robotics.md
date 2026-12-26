# World Models for Robot Planning and Control

## What is a world model?

A world model learns a predictive representation of how an environment evolves. Given observations and an action, it estimates a future state or observation. A robot can use this learned model to compare possible action sequences before acting.

A simple formulation is:

`z_t = encoder(o_t)`
`z_(t+1) ≈ f(z_t, a_t)`
`o_hat_(t+1) = decoder(z_(t+1))`

Here o is an observation, a is an action, and z is a learned latent state. Real systems may use stochastic transitions, multiple cameras, proprioception, or action chunks.

## World models versus vision-language-action policies

A vision-language-action (VLA) policy maps visual observations and language instructions to actions. A world-action model (WAM) emphasizes predicting how the world changes under candidate actions, often using video or temporal supervision.

These are not mutually exclusive categories. A predictive model can support planning, while a policy can directly map observations to actions. Comparisons must control for data, backbone, action representation, and evaluation environment.

## Why temporal prediction helps

A single image describes appearance but not motion. Predicting future observations can teach object permanence, motion, consequences of contact, temporal dependencies, and uncertainty about unobserved outcomes. Visually plausible prediction, however, does not guarantee physically valid control.

## Evaluation

- **Prediction:** future-frame or latent prediction quality.
- **Control:** task success and completion time.
- **Safety:** collisions, constraint violations, and recovery.
- **Generalization:** new objects, layouts, lighting, and action sequences.
- **Robustness:** performance under sensor noise and dynamics changes.

Use closed-loop evaluation: the robot observes consequences and replans. Open-loop prediction alone can hide compounding errors.

## Practical student experiment

In a small grid-world or 2D simulator:
1. Record state, action, and next-state transitions.
2. Train a simple dynamics predictor.
3. Enumerate short action sequences using the predictor.
4. Execute the selected first action in the simulator.
5. Reobserve and replan.
6. Compare with a reactive baseline.

This illustrates model-predictive control with a learned dynamics model.

## Common pitfalls

- Training on passive videos without action-conditioned data.
- Ignoring uncertainty and compounding prediction error.
- Optimizing pixel similarity instead of task-relevant outcomes.
- Evaluating only open-loop rollouts.
- Assuming simulation results transfer directly to physical robots.

## References

- [World Models](https://arxiv.org/abs/1803.10122)
- [Dreamer: Learning Behaviors by Latent Imagination](https://arxiv.org/abs/1912.01603)

**Key takeaway:** A world model is useful when its predictions improve decisions under feedback, not merely when its generated futures look realistic.