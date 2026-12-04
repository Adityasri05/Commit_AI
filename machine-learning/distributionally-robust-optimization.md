# Distributionally Robust Optimization (DRO)

## Why it matters
Empirical risk minimization minimizes average training loss. That can perform poorly when deployment data differs from the training sample or when a small but important subgroup is underrepresented. Distributionally robust optimization (DRO) instead optimizes against a family of plausible data distributions.

## Core idea
Let P̂ be the empirical training distribution and L(θ;P) the expected loss. A common formulation is:

```
minimize over θ:  sup over P in U(P̂)  E_(x,y)~P [ loss(fθ(x), y) ]
```

U(P̂) is an uncertainty set around the observed distribution. The inner maximization finds a challenging distribution; the outer minimization learns parameters that perform well against it.

### Practical variants
- **Group DRO:** minimize the worst average loss among predefined groups. Useful when group labels are available.
- **Wasserstein DRO:** constrain how far the adversarial distribution may move probability mass, using an optimal-transport distance.
- **CVaR optimization:** focus on the worst-loss fraction of examples rather than only the mean.

## Group DRO training sketch
For groups g=1…G, maintain group weights q:

1. Compute each group's mean batch loss Lg.
2. Update qg proportional to qg × exp(η Lg).
3. Normalize q to sum to one.
4. Update model parameters using weighted loss Σg qg Lg.

The exponentiated update increases attention to groups currently doing poorly. In practice, use stable log-space updates and ensure every group receives enough observations.

## Evaluation checklist
- Report overall and per-group metrics, not only the robust objective.
- Compare ERM and DRO on identical splits and tuning budgets.
- Test under realistic shifts; do not assume worst-group training guarantees all forms of robustness.
- Track group sample counts and uncertainty intervals.

## Pitfalls
- Noisy or tiny groups can dominate optimization.
- Group DRO cannot protect against unknown groups unless the uncertainty set captures them.
- Strong robustness constraints can reduce average accuracy.
- Choosing the uncertainty set is a modelling assumption, not a neutral implementation detail.

## Further reading
- Sagawa et al., *Distributionally Robust Neural Networks for Group Shifts* (ICLR 2020): https://arxiv.org/abs/1911.08731
- Rahimian & Mehrotra, *Distributionally Robust Optimization: A Review*: https://arxiv.org/abs/1908.05659

**Practice:** Train a classifier with ERM and Group DRO on an imbalanced dataset. Plot worst-group and average validation accuracy across epochs.