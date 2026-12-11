# GPU Memory Fragmentation in Inference Services

Repeated allocations of different sizes, variable sequence lengths and concurrent requests can make GPU memory difficult to reuse efficiently.

## Diagnose

Track allocated and reserved memory, peak values, sequence lengths, concurrency and allocator statistics. Framework-reserved memory is not the same as memory occupied by live tensors or other processes.

~~~python
import torch

if torch.cuda.is_available():
    torch.cuda.reset_peak_memory_stats()
    # Run representative inference here.
    torch.cuda.synchronize()
    print("allocated", torch.cuda.memory_allocated())
    print("reserved", torch.cuda.memory_reserved())
    print("peak", torch.cuda.max_memory_allocated())
~~~

## Mitigations

- Bound batch size and maximum sequence length.
- Use length-aware batching to reduce shape variation.
- Reuse buffers safely and avoid unnecessary tensor copies.
- Limit concurrent GPU work using measured peak memory.
- Use framework diagnostics before changing allocator settings.
- Isolate workloads with incompatible memory profiles when appropriate.

Calling empty_cache after every request usually hurts performance and does not free live tensors. Reserved memory is not automatically a leak. A tiny test batch does not represent concurrent production traffic. Allocator tuning is version- and workload-dependent; benchmark changes.

Reference: [PyTorch CUDA memory management](https://pytorch.org/docs/stable/notes/cuda.html#cuda-memory-management)
