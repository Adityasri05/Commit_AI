# Classifier Free Guidance In Diffusion

## Core idea

CFG combines conditional and unconditional noise predictions: eps_guided=eps_uncond+s*(eps_cond-eps_uncond), under a common epsilon-prediction convention. Training randomly drops conditions so one model learns both behaviors.

## How it works

At sampling time evaluate both branches and pass the combined prediction to the scheduler. Ensure the scheduler prediction type (epsilon, velocity or sample) matches the model and guidance formula.

## Practical workflow

Sweep guidance strength on fixed prompts/seeds and assess adherence, diversity, artifacts and compute.

## Pitfalls and further reading

High guidance may reduce diversity or oversaturate outputs. Libraries can use alternate conventions. https://arxiv.org/abs/2207.12598

When turning this note into an experiment, record library versions, dataset provenance, random seeds and the evaluation protocol. Prefer held-out or prospective evidence over training-set anecdotes.
