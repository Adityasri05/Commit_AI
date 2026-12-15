# Learning To Defer Human Review

## Core idea

Learning to defer lets a model either predict or route a case to a human reviewer. The objective is the quality and cost of the combined system, not model accuracy alone.

## How it works

For a defer probability g(x), model f and reviewer h, a simplified expected loss is (1-g)L(f(x),y)+gL(h(x),y)+lambda*g, where lambda captures review cost or delay. The reviewer is not assumed infallible; estimate reviewer error and disagreement from representative audits.

## Practical workflow

Build a held-out baseline, collect reviewer outcomes, train a defer policy, choose a threshold under review-capacity constraints, and report risk-versus-coverage, total cost, turnaround time and subgroup outcomes. A confidence threshold is only a baseline, not a learned policy.

## Pitfalls and review checklist

Do not report accuracy only on accepted cases while hiding deferral volume. Watch reviewer fatigue, automation bias, subgroup disparities and queue overload. Further reading: https://arxiv.org/abs/1711.06664

## Further study

Use the linked primary paper or official documentation as a starting point. Record library versions, dataset provenance, random seeds and evaluation protocol when turning these notes into an experiment.
