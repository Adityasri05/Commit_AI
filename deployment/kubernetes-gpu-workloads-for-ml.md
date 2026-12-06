# Kubernetes GPU Workloads for ML Inference

Kubernetes can schedule containerized inference services, but GPU workloads require device discovery, resource requests, capacity planning and careful rollout behavior.

## Components
- Compatible host driver and container runtime.
- NVIDIA device plugin (or vendor equivalent) exposing GPU resources.
- Pod requests/limits for extended resources such as `nvidia.com/gpu`.
- Model image, weights/configuration and health endpoints.
- Node labels/taints for GPU-capable nodes.

## Pod resource sketch
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: inference
spec:
  containers:
    - name: api
      image: example/inference:1.0
      resources:
        limits:
          nvidia.com/gpu: 1
```
The device plugin must be installed and healthy; YAML alone does not create GPU capacity. GPU extended resources are normally integer quantities.

## Production considerations
- Readiness probes should pass only after model load and warm-up.
- Use startup probes for long initialization.
- Plan GPU memory separately from CPU and RAM.
- Avoid co-locating memory-heavy models without measured isolation.
- Scale on queue depth, in-flight requests or GPU utilization—not CPU alone.
- Use node pools and autoscaling policies that account for GPU provisioning delay.

## Rollouts
Rolling deployments can temporarily need both old and new GPU capacity. Plan surge capacity or use controlled blue/green shifting. Keep rollback artifacts and verify compatibility before shifting traffic.

## Pitfalls
GPU utilization is not useful throughput. Small batches may underuse hardware; oversized batches increase latency and memory pressure. A Ready pod can still return wrong predictions, so add application-level smoke checks.

## References
- [Kubernetes scheduling GPUs](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)
- [NVIDIA Kubernetes device plugin](https://github.com/NVIDIA/k8s-device-plugin).