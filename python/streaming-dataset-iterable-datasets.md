# Streaming Datasets with PyTorch IterableDataset

Large datasets may not fit in RAM or may arrive from sequential files, object storage, or message systems. PyTorch's `IterableDataset` yields examples incrementally instead of requiring random access by index.

## Map-style versus iterable

- **Map-style Dataset:** implements `__getitem__` and usually `__len__`; a sampler requests specific indices.
- **IterableDataset:** implements `__iter__`; samples are yielded as the source is traversed.

Iterable datasets generally do not support ordinary index-based random shuffling. A bounded buffer can provide approximate streaming shuffle.

## Minimal JSONL example

```python
import json
from torch.utils.data import IterableDataset, DataLoader

class JsonlDataset(IterableDataset):
    def __init__(self, path):
        self.path = path

    def __iter__(self):
        with open(self.path, "r", encoding="utf-8") as handle:
            for line in handle:
                if line.strip():
                    record = json.loads(line)
                    yield record["text"], int(record["label"])

dataset = JsonlDataset("train.jsonl")
loader = DataLoader(dataset, batch_size=32, num_workers=0)

for texts, labels in loader:
    # Tokenize and train on this batch.
    pass
```

The example assumes trusted JSONL with consistent fields. Production code should validate records and define behavior for malformed lines.

## Worker sharding

A common mistake is letting every DataLoader worker iterate over the entire source. That duplicates examples. Use `torch.utils.data.get_worker_info()` inside `__iter__` to shard work across workers. Distributed training must also partition across ranks; the scheme must avoid overlap and account for uneven source lengths.

## Buffer shuffling

A bounded shuffle buffer improves mixing without loading the full corpus. It is approximate: a small buffer cannot create a uniformly random permutation of an arbitrarily large stream.

## Reproducibility and performance

Seed each worker deliberately, record source snapshots and offsets, and define how checkpoints resume the stream. Measure examples per second and data-loader wait time. Use bounded prefetching to avoid unbounded memory growth.

Check worker and rank sharding for duplicates and omissions. Keep transformations consistent with validation and serving.

## Practice

Create a JSONL file larger than available memory, stream it through an IterableDataset, and count examples. Add multiple workers and verify each record is emitted exactly once. Then test rank-aware sharding in a simulated distributed setup.

## References

- [PyTorch IterableDataset](https://pytorch.org/docs/stable/data.html#torch.utils.data.IterableDataset)
- [PyTorch data loading tutorial](https://pytorch.org/tutorials/beginner/basics/data_tutorial.html)

**Key takeaway:** Streaming avoids loading an entire corpus into memory, but worker and rank sharding are essential to prevent duplicated training examples.