# Causal Forests For Heterogeneous Effects

## Core idea

Causal forests estimate tau(x)=E[Y(1)-Y(0)|X=x], the conditional treatment effect. They differ from predictive forests because one potential outcome is missing for each unit.

## How it works

Honest trees separate split selection from effect estimation; forests average local estimates. Identification needs consistency, conditional exchangeability, overlap and an appropriate interference assumption. Observational studies need a defensible confounder set and sensitivity analysis.

## Practical workflow

Check propensity overlap, nuisance-model quality, confidence intervals, placebo outcomes and held-out policy value. EconML provides CausalForestDML for a practical implementation.

## Pitfalls and further reading

Do not interpret uplift as an individual's guaranteed response. Poor overlap and unmeasured confounding can invalidate conclusions. https://arxiv.org/abs/1610.01271

When turning this note into an experiment, record library versions, dataset provenance, random seeds and the evaluation protocol. Prefer held-out or prospective evidence over training-set anecdotes.
