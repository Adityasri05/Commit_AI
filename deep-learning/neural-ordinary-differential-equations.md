# Neural Ordinary Differential Equations

Neural ordinary differential equations (Neural ODEs) model hidden-state evolution as a continuous-time dynamical system rather than a fixed stack of layers.

## Core idea

A residual network can be written as:

```text
h(t + Δt) = h(t) + Δt · f(h(t), t, θ)
```

As the step size becomes small, this approaches the ODE:

```text
dh(t)/dt = f(h(t), t, θ)
h(0) = x
```

A numerical ODE solver integrates the dynamics from an initial state to a requested time. The function `f` is a neural network whose parameters are learned.

## Why use a continuous-depth model?

- The solver can choose integration steps based on the dynamics.
- The same model can be queried at different times.
- Continuous-time formulations are natural for irregularly sampled observations.
- The framework connects deep learning with dynamical systems.

## Training and adjoints

Gradients can be computed by differentiating through solver operations or by solving an adjoint sensitivity equation backward in time. The adjoint approach can reduce activation-memory requirements, but numerical error and solver tolerances matter. It is not automatically more accurate or faster.

## Practical experiment

1. Fit a small residual network to a toy classification dataset.
2. Build a Neural ODE with a small MLP as its vector field.
3. Compare accuracy, wall-clock time, function evaluations, and memory.
4. Vary solver tolerances and inspect the accuracy–cost trade-off.

## Pitfalls

- Adaptive solvers may perform many function evaluations on difficult dynamics.
- Loose tolerances can change predictions and gradients.
- Stiff dynamics can make explicit solvers inefficient.
- Continuous depth does not guarantee better generalization.

## Further reading

- Chen et al., *Neural Ordinary Differential Equations* (NeurIPS 2018): https://arxiv.org/abs/1806.07366
- torchdiffeq: https://github.com/rtqichen/torchdiffeq

**Takeaway:** Neural ODEs replace a fixed sequence of transformations with a learned dynamical system plus a numerical solver.