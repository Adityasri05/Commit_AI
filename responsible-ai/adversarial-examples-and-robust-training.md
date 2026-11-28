# Adversarial Examples and Robust Training

An adversarial example is an input deliberately modified to cause a model to make an incorrect prediction. The change may be small under a chosen mathematical distance, yet alter the model's output.

Adversarial robustness is a security and reliability property. Evaluate it with an explicit threat model rather than a vague claim that a model is “robust.”

## Threat model first

Specify what the attacker can observe (outputs, confidence scores, or only a decision), what can be changed (pixels, text tokens, features, or physical inputs), the allowed perturbation size and structure, whether model parameters are known, and what failure means.

A norm constraint is only one possible model of realistic change. An L-infinity pixel bound may not describe physical-world lighting, viewpoint, or sensor manipulation.

## Gradient-based attacks

For a differentiable classifier with loss L(theta, x, y), the Fast Gradient Sign Method (FGSM) creates a one-step perturbation:

    x_adv = clip(x + epsilon * sign(grad_x L(theta, x, y)))

Projected Gradient Descent (PGD) applies repeated gradient steps and projects the result back into the allowed perturbation set:

    x_(t+1) = Project_X(x_t + alpha * sign(grad_x L(theta, x_t, y)))

Random initialization inside the constraint set is commonly used for stronger evaluation. Targeted attacks change the objective to increase the score of a chosen target class.

These formulas describe attacks for authorized robustness testing. Evaluate on the correct input scale and apply clipping and normalization consistently.

## Adversarial training

A common robust optimization objective is:

    min_theta E_(x,y) [ max_(delta in Delta) L(theta, x + delta, y) ]

The inner maximization searches for a difficult allowed perturbation. The outer minimization trains the model to reduce loss on those examples.

Adversarial training can improve robustness to the specified threat model, but may reduce clean accuracy, require substantial compute, and fail against attacks outside the training assumptions.

## Evaluation protocol

1. Record clean accuracy and normal operating conditions.
2. Define perturbation constraints and attacker knowledge.
3. Evaluate several attack strengths and multiple restarts where appropriate.
4. Check targeted and untargeted failure modes when relevant.
5. Report robust accuracy at each stated threat level.
6. Test distribution shifts and non-gradient attacks as appropriate.
7. Preserve exact preprocessing, checkpoint, and attack configuration.

A weak attack implementation can make a vulnerable model look robust. Use validated libraries and inspect attack success, not just whether code ran.

## Defenses and limitations

- Adversarial training can improve robustness within a specified threat model.
- Input transformations and denoising may help some cases but can be bypassed.
- Randomization alone is not proof of robustness.
- Certified methods can provide guarantees under formal assumptions, often with accuracy or scalability trade-offs.
- Monitoring and fallback behavior remain necessary after deployment.

## Common pitfalls

- Reporting a single epsilon without explaining its units.
- Comparing models with different preprocessing or attack budgets.
- Evaluating only one weak attack.
- Assuming digital robustness implies physical robustness.
- Treating clean accuracy as a complete safety measure.
- Ignoring legitimate input variation and accessibility.

## Practice

Train a small image classifier with standard empirical risk minimization and with adversarial training on a public benchmark. Compare clean accuracy and robust accuracy across several perturbation budgets. Keep the test set separate from attack tuning.

## References

- [Goodfellow, Shlens, and Szegedy: Explaining and Harnessing Adversarial Examples](https://arxiv.org/abs/1412.6572)
- [Madry et al.: Towards Deep Learning Models Resistant to Adversarial Attacks](https://arxiv.org/abs/1706.06083)
- [RobustBench](https://robustbench.github.io/)

**Key takeaway:** Robustness claims are meaningful only when the attacker, allowed changes, evaluation procedure, and limitations are stated explicitly.