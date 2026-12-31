# Replication Gates for Autonomous ML Research Agents

An autonomous ML research agent proposes a change, runs an experiment, reads the metric, and decides what to try next. A single run is weak evidence: a promising idea can fail because the experiment was broken or under-resourced, while a weak idea can appear successful because of a favorable random seed.

A research agent should therefore separate **diagnosing a run** from **deciding whether a hypothesis is supported**.

## Two errors to prevent

### False rejection

A candidate is discarded even though its underlying idea may be useful. Possible causes include:

- implementation bugs, shape errors, or non-finite values;
- data-loading or preprocessing failures;
- timeouts, out-of-memory errors, or insufficient training budget;
- an evaluation metric that does not measure the stated objective;
- a genuine negative result from the hypothesis itself.

A failed process is not automatically evidence that the research idea is bad.

### False acceptance

A candidate is kept because one run looks unusually good. Random initialization, data order, stochastic augmentation, and noisy evaluation can produce a lucky result. Selecting the best result from many trials also creates a winner's-curse effect: the selected score tends to overestimate its expected performance.

## A two-stage evidence gate

### Stage 1: Diagnose before updating research memory

When a run fails or underperforms:

1. Preserve the exact code revision, configuration, data version, seed, logs, and exit status.
2. Check deterministic failure signals first: exceptions, invalid tensor shapes, NaN/Inf values, missing artifacts, and incomplete data.
3. Check resource and protocol issues: wall-clock limit, memory limit, training steps, split construction, and metric implementation.
4. Form a small set of competing explanations rather than immediately labeling the hypothesis as wrong.
5. Run the cheapest discriminating probe, such as a tiny-batch smoke test, a longer-budget rerun, or an independent metric check.
6. Store the outcome together with its attributed cause and supporting evidence.

Do not let an LLM's explanation replace executable checks. A model can summarize logs, but deterministic validators should establish facts such as process exit status, tensor finiteness, artifact existence, and split integrity.

### Stage 2: Confirm promising results on fresh randomness

Before accepting a candidate as a real improvement:

1. Freeze the candidate code and configuration.
2. Choose confirmation seeds that were not used to select the candidate.
3. Run the baseline and candidate under matched conditions for each seed.
4. Compute per-seed differences using the predeclared primary metric.
5. Report the mean or median effect, uncertainty interval, and variability across seeds.
6. Check safety, latency, memory, and cost constraints as well as the headline metric.
7. Accept only if a predeclared practical and statistical rule is satisfied.

A fresh seed is not a substitute for a fresh test set when repeated tuning has leaked information from the test data. Keep final evaluation data inaccessible during the research loop.

## A simple confirmation harness

The following example evaluates a frozen candidate and baseline on matched seeds. The `run_experiment` function is intentionally a placeholder for your own training and evaluation code.

~~~python
from statistics import mean, stdev

SELECTION_SEEDS = [11, 23, 37]
CONFIRMATION_SEEDS = [101, 211, 307, 401, 503]


def run_experiment(config, seed):
    """Return a metric from one fully logged training run."""
    raise NotImplementedError


def confirm_candidate(baseline_config, candidate_config):
    differences = []

    for seed in CONFIRMATION_SEEDS:
        baseline = run_experiment(baseline_config, seed)
        candidate = run_experiment(candidate_config, seed)
        differences.append(candidate - baseline)

    return {
        "per_seed_differences": differences,
        "mean_improvement": mean(differences),
        "sample_std": stdev(differences) if len(differences) > 1 else 0.0,
    }
~~~

This is a teaching scaffold, not a complete statistical test. Choose the number of seeds and uncertainty method based on expected variance, compute budget, and the decision's risk. For small samples, do not treat a normal-approximation interval as automatically reliable.

## Evidence record for each experiment

Keep an append-only record with:

| Field | Why it matters |
|---|---|
| Hypothesis and predicted effect | Makes the claim testable |
| Code, data, and config hashes | Identifies the exact experiment |
| Seed and resource budget | Explains stochastic and compute conditions |
| Exit status and failure signals | Separates system faults from model results |
| Metric definition and split ID | Prevents ambiguous comparisons |
| Diagnosis and probe evidence | Makes a negative result interpretable |
| Confirmation runs | Shows whether a win survives fresh randomness |
| Decision and rationale | Makes memory updates auditable |

A research agent should preserve uncertainty. Use states such as `unresolved`, `implementation_failure`, `resource_limited`, `metric_or_data_issue`, `not_supported`, and `replicated`. Avoid permanently deleting a hypothesis after one ambiguous run.

## Evaluation of the research agent

Evaluate the decision process, not only the final model score. Useful measurements include:

- **False-rejection rate:** useful candidates incorrectly discarded after confounded failures.
- **False-acceptance rate:** candidates promoted despite failing confirmation.
- **Diagnosis accuracy:** agreement between attributed causes and independently verified causes.
- **Confirmation cost:** additional compute used to validate a candidate.
- **Time to reliable result:** elapsed time until a supported decision is reached.
- **Research utility:** quality of confirmed improvements under a fixed compute budget.

Use controlled faults and known synthetic effects to test diagnosis. Keep confirmation seeds and final tasks hidden from the agent while it searches. Compare against simple baselines such as one-run selection, fixed multi-seed evaluation, and a rule-based failure classifier.

## Common pitfalls

- Rerunning until a favorable seed appears and reporting only that run.
- Reusing confirmation seeds during candidate selection.
- Changing code, data, and compute budget simultaneously during diagnosis.
- Treating a timeout or OOM as evidence against the scientific hypothesis.
- Letting an LLM judge its own proposed experiment without independent checks.
- Ignoring the cost of confirmation or the risk of repeated test-set use.
- Storing a binary success/failure label without the conditions that produced it.

## Practice exercise

Build a small tabular classification experiment with a baseline and one proposed improvement. Inject three controlled faults: a broken feature column, an insufficient training budget, and a genuinely ineffective change. Then create a candidate that improves the selection-seed score but not the fresh-seed average.

Implement the two-stage gate. Verify that the system diagnoses the injected faults, avoids discarding the under-budget candidate as a scientific failure, and rejects the lucky winner after confirmation. Record all runs and compare compute cost with a one-run baseline.

## References

- [A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems (DEC-MEM)](https://arxiv.org/abs/2612.14007)
- [RML-Agent research code](https://github.com/facebookresearch/rml-agent)
- [Paired permutation tests for comparing models](../machine-learning/paired-permutation-tests-for-model-comparison.md)
- [Reproducible ML experiment manifests](./ml-experiment-reproducibility-manifest.md)

**Key takeaway:** A research agent should not learn from a metric until it knows what produced that metric. Diagnose ambiguous failures, confirm apparent wins on fresh randomness, and preserve the evidence behind every decision.
