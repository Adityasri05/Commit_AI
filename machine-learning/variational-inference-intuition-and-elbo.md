# Variational Inference and the Evidence Lower Bound

Bayesian inference often requires a posterior p(z|x) that is difficult to compute exactly. Variational inference chooses a tractable family q_phi(z) and optimizes its parameters to approximate that posterior.

## ELBO

Minimizing KL divergence from q to the true posterior is equivalent to maximizing:

    ELBO = E_q[log p(x,z) - log q(z)]

The ELBO is a lower bound on log p(x); the gap is the KL divergence between the approximation and the posterior.

## Reparameterization

For a Gaussian latent variable, write z = mu_phi(x) + sigma_phi(x) * epsilon, with epsilon sampled from a standard normal. This lets gradients flow through the mean and scale while randomness is isolated in epsilon.

## Workflow

1. Choose an approximate family, such as a diagonal Gaussian.
2. Parameterize its mean and scale.
3. Estimate the expectation with Monte Carlo samples.
4. Optimize the ELBO.
5. Inspect data-fit and KL terms separately.

VI appears in variational autoencoders, approximate Bayesian neural networks and latent-variable models.

## Pitfalls

Mean-field approximations can miss dependencies. A high ELBO does not guarantee every downstream quantity is accurate. Powerful decoders can cause posterior collapse. Compare approximation families and check sensitivity to initialization.

References: [Blei et al., Variational Inference: A Review](https://arxiv.org/abs/1601.00670), [Kingma & Welling, Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114)
