# Reservoir Sampling for Unbounded Data Streams

When a dataset is too large to store or records arrive continuously, reservoir sampling maintains a uniformly random sample of fixed size k from a stream whose final length is unknown.

After processing n items, every item seen so far has probability k/n of being in the reservoir.

## Algorithm R

1. Put the first k items into the reservoir.
2. For the i-th item after that (one-based indexing), draw j uniformly from 1 through i.
3. If j ≤ k, replace reservoir[j - 1] with the new item.
4. Otherwise discard it.

## Python implementation

```python
import random

def reservoir_sample(stream, k, seed=7):
    if k < 0:
        raise ValueError("k must be non-negative")
    rng = random.Random(seed)
    reservoir = []

    for i, item in enumerate(stream):
        if i < k:
            reservoir.append(item)
        elif k:
            j = rng.randrange(i + 1)
            if j < k:
                reservoir[j] = item
    return reservoir
```

The function uses O(k) memory and processes each item once. It returns fewer than k items if the stream itself is shorter than k.

## Why it is uniform

An item among the first k enters initially. Each later item is selected with probability k/n at stream length n. Existing items survive subsequent replacement steps with the corresponding probability, leaving every item with equal final inclusion probability k/n.

## Variants and caveats

- Weighted sampling requires a different algorithm.
- Combining reservoirs from partitions requires weighting by partition sizes.
- A deterministic seed reproduces a sample only if stream order is stable.
- Reservoir sampling is not stratified sampling; rare groups may be absent.
- Record source version and offsets when reproducibility matters.

## ML use cases

Sample a slice of huge logs for inspection, build a bounded human-review queue, or sample streaming events for exploratory analysis. For imbalanced classification, monitor class representation and choose a design aligned with the evaluation question.

## Practice

Generate a stream of integers from 0 to 99,999. Sample k=100 repeatedly with different seeds and estimate how often early, middle, and late values are selected. Check approximate uniformity.

## References

- Vitter, *Random Sampling with a Reservoir* (1985): https://doi.org/10.1145/3147.3165
- [Python random documentation](https://docs.python.org/3/library/random.html)

**Key takeaway:** Reservoir sampling gives a uniform fixed-size sample from a one-pass stream using bounded memory.