# Python Generators for Memory-Efficient ML Pipelines

A generator yields values lazily instead of materializing an entire dataset in memory. This helps with large files, streaming events and on-demand preprocessing.

## Generator function

```python
def read_examples(paths):
    for path in paths:
        with open(path, encoding="utf-8") as f:
            for line in f:
                if line.strip():
                    yield parse_example(line)
```

Calling `read_examples(paths)` returns an iterator. Execution pauses at each `yield` and resumes on the next request. The file is opened only while its path is being processed.

## Compose transformations

```python
def batches(examples, batch_size):
    batch = []
    for example in examples:
        batch.append(example)
        if len(batch) == batch_size:
            yield batch
            batch = []
    if batch:
        yield batch

for batch in batches(read_examples(files), 64):
    train_step(batch)
```

A real pipeline should validate records, handle malformed input explicitly and avoid silently dropping examples.

## Iterator behavior
- Iterators are usually single-pass; create a fresh iterator for another epoch.
- A generator is exhausted after iteration.
- Lazy pipelines reduce peak memory but do not guarantee faster execution.
- Keep file/network resources in context managers or generator scopes.
- Use bounded prefetch queues when preprocessing and training should overlap.

## PyTorch integration

A custom `IterableDataset` can stream records. With multiple DataLoader workers, shard the source among workers; otherwise each worker may emit duplicate examples. Define deterministic shuffling or buffering when training requires randomized data.

## Pitfalls

Unbounded caching turns a lazy pipeline into an in-memory dataset. Slow Python parsing can starve the accelerator. Measure data-loader wait time and keep a reproducible sample for debugging.

## Practice

Compare peak RAM and examples/second for loading a CSV fully with pandas versus iterating line-by-line. Verify both paths produce the same number of valid records.

## References
- [Python generators](https://docs.python.org/3/howto/functional.html#generators)
- [PyTorch data loading](https://pytorch.org/docs/stable/data.html).