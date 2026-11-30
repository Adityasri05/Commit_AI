# Knowledge Distillation

Knowledge distillation transfers behavior from a larger teacher model to a smaller student. The aim is often lower inference latency, memory use, or deployment cost while retaining task quality.

## Soft targets

The teacher produces logits z. Softmax with temperature T gives a softened class distribution:

p(i) = exp(z_i/T) / sum_j exp(z_j/T)

A higher temperature reveals relative similarity between classes. A common objective combines task loss and KL divergence between teacher and student distributions:

L = lambda * L_task + (1-lambda) * T^2 * KL(p_teacher || p_student)

The T-squared factor compensates for gradient scaling. Framework KL APIs differ in whether they expect probabilities or log-probabilities; verify the convention.

## Distillation variants

- **Response-based:** match output probabilities or logits.
- **Feature-based:** align intermediate hidden representations.
- **Relation-based:** match relationships among examples or features.
- **Online:** teacher and student or peer models learn together.
- **Self-distillation:** a model teaches another stage or version of itself.

## Practical workflow

1. Establish teacher and student-only baselines.
2. Select a student architecture for the target hardware budget.
3. Freeze the teacher and compute its outputs without gradients.
4. Tune temperature and hard/soft loss weight on validation data.
5. Compare task quality, calibration, latency, peak memory, and model size.
6. Benchmark on the actual deployment device.

## Pitfalls

A weak teacher transfers errors. A student with insufficient capacity cannot reproduce every behavior. Distillation does not guarantee fairness or calibration. Incompatible label spaces need an explicit mapping. Document teacher version, student architecture, data, hyperparameters, and compute.

Interview takeaway: explain the soft-target objective, the role of temperature, and why deployment metrics matter in addition to accuracy.

Further reading: Hinton, Vinyals & Dean, Distilling the Knowledge in a Neural Network (2015); https://pytorch.org/tutorials/
