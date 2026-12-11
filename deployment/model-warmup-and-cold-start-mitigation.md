# Model Warmup and Cold-Start Mitigation

New inference processes can be slow while loading weights, creating device contexts, compiling kernels, allocating memory and initializing lazy components.

## Warmup strategy

1. Load the exact production model and tokenizer.
2. Initialize device and precision settings.
3. Run representative input shapes through preprocessing and inference.
4. Synchronize the device when measuring GPU work.
5. Confirm outputs are finite and valid.
6. Mark the instance ready only after initialization succeeds.

Use synthetic or approved test inputs, not customer data.

## Readiness lifecycle

    STARTING -> LOADING -> WARMING -> READY
                         \-> FAILED
    READY -> DRAINING -> STOPPED

Readiness should fail until the model can serve valid requests. Liveness should indicate process health, not whether a long model load has finished.

## Mitigations and pitfalls

Keep a small minimum replica count for latency-sensitive services; prefetch versioned artifacts; warm common shapes; include startup delay in autoscaling; measure cold-start p50/p95 separately from steady-state latency.

Warmup can compete with live traffic for GPU memory. A warmup path unlike production misses compilation costs. Readiness set too early causes failed requests. Excess idle replicas can be expensive.

References: [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/), [CUDA Best Practices](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
