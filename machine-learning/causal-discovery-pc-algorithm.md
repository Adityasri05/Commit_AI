# Constraint-Based Causal Discovery with the PC Algorithm

Causal inference often starts with a graph chosen using domain knowledge. Causal discovery takes a different route: it uses observational data and assumptions to estimate a graph of possible causal relationships.

The **PC algorithm** (named after Peter Spirtes and Clark Glymour) is a constraint-based method. It tests conditional independencies to remove edges and then orients some remaining edges using collider and graph-orientation rules.

It is useful for learning how causal structure can be inferred from data, but its output is not automatically a proven causal explanation.

## 1. The central idea: conditional independence

Variables X and Y are conditionally independent given a set Z when learning X provides no additional information about Y once Z is known. It is written:

\[
X \perp\!\!\!\perp Y \mid Z
\]

The PC algorithm begins with a fully connected undirected graph. It repeatedly tests whether pairs of variables become conditionally independent after conditioning on subsets of their neighboring variables. If a suitable separating set is found, the edge is removed.

For example, suppose the data-generating graph is:

\[
X \rightarrow Z \leftarrow Y
\]

Here Z is a collider. X and Y may be marginally independent, but conditioning on Z can make them statistically dependent. This is one reason conditioning on arbitrary variables can create bias.

## 2. High-level algorithm

1. **Initialize:** connect every pair of observed variables with an undirected edge.
2. **Test marginal independence:** remove edges for pairs judged independent without conditioning variables.
3. **Increase conditioning-set size:** test pairs conditional on subsets of their current neighbors.
4. **Record separating sets:** when an edge is removed, save the conditioning set that made the pair independent.
5. **Orient unshielded colliders:** for A—B—C where A and C are not adjacent, orient A → B ← C when B is not in the separating set for A and C.
6. **Apply orientation rules:** propagate directions that avoid introducing new unshielded colliders or directed cycles, subject to the algorithm's rules.

The result is generally a **CPDAG** (completed partially directed acyclic graph), representing a Markov equivalence class: multiple DAGs can encode the same conditional-independence structure.

## 3. Important assumptions

Interpretation depends on assumptions that cannot be verified from the observational table alone:

- **Causal sufficiency:** no unmeasured common causes of the observed variables. If latent confounders are plausible, consider methods designed for latent variables, such as FCI.
- **Causal Markov condition:** the graph implies the conditional independencies represented in the distribution.
- **Faithfulness:** observed conditional independencies arise from graph structure, not exact parameter cancellations.
- **Acyclicity:** the causal graph has no directed cycles.
- **Reliable independence tests:** the statistical tests have adequate power and appropriate assumptions for the data type and sample size.

Violations can produce incorrect edges or directions. A discovered graph is conditional on the chosen variables, test, significance level, and assumptions.

## 4. A small implementation with Python

The `causal-learn` package provides a PC implementation. Install it with:

```bash
pip install causal-learn pandas numpy
```

Example using continuous synthetic data:

```python
import numpy as np
from causallearn.search.ConstraintBased.PC import pc
from causallearn.utils.cit import fisherz

rng = np.random.default_rng(7)
n = 2_000

# Ground-truth structure: X -> Z <- Y, and Z -> W
x = rng.normal(size=n)
y = rng.normal(size=n)
z = 0.9 * x + 0.8 * y + rng.normal(scale=0.6, size=n)
w = 1.1 * z + rng.normal(scale=0.7, size=n)

data = np.column_stack([x, y, z, w])

# Fisher-Z is an independence test for suitable continuous,
# approximately Gaussian settings. Choose alpha deliberately.
result = pc(data, alpha=0.01, indep_test=fisherz)

# The returned graph contains edge endpoints and orientation marks.
# Inspect it with the package's graph utilities or visualization.
print(result.G)
```

This is a demonstration, not a guarantee that the exact ground-truth DAG will be recovered in every run. Finite samples, test assumptions, and significance thresholds affect the output. The PC algorithm may leave some edges unoriented because the data identify only an equivalence class.

## 5. Choosing and checking independence tests

- **Fisher-Z:** commonly used for continuous variables under assumptions related to Gaussian distributions and linear partial correlations.
- **Chi-square / G-square tests:** often used for discrete variables, but sparse contingency tables can make tests unreliable.
- **Kernel-based tests:** can capture some nonlinear dependencies, with higher computational cost and tuning considerations.

Do not choose a test only because it is the package default. Match it to variable types, sample size, distributional assumptions, and plausible nonlinear relationships.

## 6. Practical validation checklist

Before interpreting a discovered graph:

- Define the population and variables before running the algorithm.
- Remove identifiers and duplicated or deterministically derived columns.
- Check missingness, measurement error, outliers, and sample size.
- Repeat discovery across reasonable significance levels and bootstrap samples.
- Report edges and directions that are stable versus uncertain.
- Compare the result with domain knowledge and known temporal ordering.
- Treat domain constraints as explicit assumptions, not as evidence discovered from the data.
- Avoid interpreting a CPDAG's undirected edge as a known causal direction.

A useful robustness exercise is to run the algorithm on bootstrap samples and report how often each adjacency and orientation appears. Stability is informative, but it does not prove causal truth.

## 7. Common pitfalls

1. **Reading every arrow as proven causality:** arrows are inferred under assumptions and may be only partially identified.
2. **Ignoring latent confounding:** ordinary PC assumes causal sufficiency; hidden common causes can invalidate the result.
3. **Using an unsuitable independence test:** incorrect test assumptions can systematically distort the graph.
4. **Treating a CPDAG as one unique DAG:** unresolved directions are meaningful uncertainty.
5. **Overlooking sample size:** the number of conditional-independence tests grows quickly as conditioning sets become larger.
6. **Confusing prediction with discovery:** a predictive feature importance ranking is not a causal graph.

## 8. Practice exercise

Generate data for the structure X → Z ← Y and Z → W. Run PC with several alpha values and at least 50 bootstrap samples. Record:

- adjacency frequency for each variable pair;
- direction frequency where an edge is oriented;
- how the recovered graph changes with alpha;
- whether the collider at Z is consistently identified.

Then add an unobserved common cause of X and Y in the data generator. Explain why the causal-sufficiency assumption is no longer appropriate and why ordinary PC may return a misleading graph.

## References

- Spirtes, Glymour, and Scheines, *Causation, Prediction, and Search* (2nd ed.).
- [causal-learn: Python causal discovery library](https://github.com/py-why/causal-learn)
- [PC algorithm documentation in causal-learn](https://causal-learn.readthedocs.io/)
- [Causal Inference: What If — Hernán and Robins](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/)

**Key takeaway:** PC discovers a graph compatible with tested conditional independencies under strong assumptions. Treat its output as a hypothesis to validate, not as automatic proof of causation.
