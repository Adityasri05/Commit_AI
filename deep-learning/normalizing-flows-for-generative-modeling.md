# Normalizing Flows for Generative Modeling

A normalizing flow transforms a simple probability distribution into a richer one through invertible mappings.

## Change of variables

For invertible z=f(x):

    log p_X(x) = log p_Z(f(x)) + log|det(df/dx)|

The Jacobian determinant corrects for volume expansion or contraction. Across a chain of transformations, log-determinants add.

## Coupling layers

Split x into x_a and x_b. Keep x_a unchanged, then transform x_b with scale and shift functions conditioned on x_a. This structure makes inversion and determinant calculation efficient.

## Training workflow

1. Select a base density such as a standard Gaussian.
2. Stack invertible transformations with tractable Jacobians.
3. Maximize training-data log likelihood.
4. Validate likelihood and sample quality on held-out data.
5. Check numerical conditioning and invertibility.

Flows provide tractable likelihoods and exact sampling transformations, but invertibility constrains architecture design. Exact likelihood does not guarantee perceptually superior samples. Deep transformations can also become numerically unstable.

References: [Rezende & Mohamed](https://arxiv.org/abs/1505.05770), [Real NVP](https://arxiv.org/abs/1605.08803)
