# State Space Models For Sequence Learning

## Core idea

A state-space model has dh/dt=A h+B x and y=C h+D x; discretization yields h_t=A_bar h_(t-1)+B_bar x_t. Structured formulations can exploit convolution or parallel scans.

## How it works

Selective SSMs make dynamics input-dependent. Compared with dense attention, SSMs have different memory and compute trade-offs; attention provides direct pairwise token interaction while SSMs propagate through a state.

## Practical workflow

Evaluate long-range retrieval, context scaling, training throughput, streaming latency and memory against attention baselines using the same data and compute budget.

## Pitfalls and further reading

An efficient recurrence does not guarantee long-range recall. Discretization, state size, initialization and kernels matter. https://arxiv.org/abs/2111.00396

When turning this note into an experiment, record library versions, dataset provenance, random seeds and the evaluation protocol. Prefer held-out or prospective evidence over training-set anecdotes.
