# Gaussian Mixture Models and the EM Algorithm

A Gaussian Mixture Model (GMM) represents data as a weighted combination of several Gaussian distributions. It is a probabilistic clustering method: instead of assigning each observation to exactly one cluster during fitting, it estimates the probability that the observation came from each component.

## Mixture model

For an observation x and K components:

\[
p(x)=\sum_{k=1}^{K}\pi_k\,\mathcal{N}(x\mid\mu_k,\Sigma_k)
\]

- \(\pi_k\) is the mixture weight for component k. Weights are non-negative and sum to one.
- \(\mu_k\) is the component mean.
- \(\Sigma_k\) is its covariance matrix.
- Each component describes one Gaussian-shaped region of the feature space.

The posterior probability that x belongs to component k is called its **responsibility**.

## Expectation-Maximization

The component assignments are hidden, so GMM parameters are commonly estimated with Expectation-Maximization (EM).

### E-step

Using the current parameters, calculate responsibilities:

\[
r_{ik}=
\frac{\pi_k\mathcal{N}(x_i\mid\mu_k,\Sigma_k)}
{\sum_j\pi_j\mathcal{N}(x_i\mid\mu_j,\Sigma_j)}
\]

Each row of responsibilities sums to one. An observation can belong partly to several components.

### M-step

Update each component using the responsibilities as weights:

\[
N_k=\sum_i r_{ik},\quad
\pi_k=\frac{N_k}{N}
\]

\[
\mu_k=\frac{1}{N_k}\sum_i r_{ik}x_i
\]

\[
\Sigma_k=\frac{1}{N_k}\sum_i r_{ik}(x_i-\mu_k)(x_i-\mu_k)^T
\]

EM alternates these steps until the likelihood improvement becomes small or a maximum iteration count is reached. Each ideal EM iteration does not decrease the training-data likelihood, but it can converge to a local optimum.

## Scikit-learn example

~~~python
from sklearn.mixture import GaussianMixture
from sklearn.preprocessing import StandardScaler

X_scaled = StandardScaler().fit_transform(X)

candidates = []
for k in range(1, 9):
    model = GaussianMixture(
        n_components=k,
        covariance_type="full",
        n_init=5,
        reg_covar=1e-5,
        random_state=42,
    ).fit(X_scaled)
    candidates.append((model.bic(X_scaled), k, model))

bic, best_k, best_model = min(candidates, key=lambda item: item[0])

soft_membership = best_model.predict_proba(X_scaled)
hard_labels = soft_membership.argmax(axis=1)

print("Selected components:", best_k)
print("BIC:", bic)
print("First observation responsibilities:", soft_membership[0])
~~~

BIC is a model-selection aid, not proof that the selected components are meaningful. Compare candidates on the same dataset and feature representation.

## Covariance choices

Scikit-learn supports several covariance structures:

- **full:** each component has its own unrestricted covariance matrix.
- **tied:** all components share one full covariance matrix.
- **diag:** each component has a diagonal covariance matrix.
- **spherical:** each component has one variance value.

More flexible covariance structures can fit richer shapes but need more data and parameters. Regularization through reg_covar can help prevent singular covariance estimates.

## GMM versus K-means

K-means assigns each point to its nearest centroid and is based on squared Euclidean distance. A GMM models probability distributions and can represent elliptical components with different covariance structures. Under restrictive covariance assumptions, the two methods can produce similar partitions, but they optimize different objectives.

Use GMM when soft assignments or probabilistic density estimates are useful. Do not interpret a component as a real-world category without domain validation.

## Common pitfalls

- Choosing K only because it gives a visually attractive plot.
- Running EM once and assuming the solution is globally optimal.
- Ignoring feature scaling when units differ.
- Fitting too many components to a small dataset.
- Treating low responsibility margins as certain assignments.
- Assuming Gaussian components can represent every cluster geometry.
- Comparing BIC values across different datasets or feature transformations as if they were directly equivalent.

## Practice

Generate data from three Gaussian components with different covariance shapes. Fit K-means and GMM, compare hard assignments, inspect soft responsibilities, and plot BIC across several component counts.

## References

- [Scikit-learn: Gaussian mixture models](https://scikit-learn.org/stable/modules/mixture.html)
- [Dempster, Laird and Rubin, Maximum Likelihood from Incomplete Data via the EM Algorithm](https://doi.org/10.1111/j.2517-6161.1977.tb01600.x)

**Key takeaway:** A GMM gives probabilistic cluster membership by fitting a mixture of distributions. EM is sensitive to initialization and model assumptions, so compare multiple starts and validate the components beyond a single score.
