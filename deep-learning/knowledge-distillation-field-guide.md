# Knowledge Distillation for Compact Neural Models

Knowledge distillation transfers useful behavior from a larger teacher model to a smaller student model. The goal is often lower inference latency, memory use, or serving cost while retaining acceptable task quality.

## Why soft targets help

A teacher's probability distribution contains more information than a one-hot label. It can express similarity between classes and relative uncertainty. The student learns from both the ground-truth labels and the teacher's softened distribution.

A common objective is:

L = alpha * CE(y, p_student) + (1 - alpha) * T^2 * KL(p_teacher_T || p_student_T)

Here T is the temperature, alpha balances supervised and distillation losses, and the T-squared factor compensates for gradient scaling in common formulations. Implementations differ, so document the exact loss and reduction.

## Distillation types

- **Response-based:** Match teacher logits or probabilities.
- **Feature-based:** Match intermediate representations.
- **Relation-based:** Match relationships between examples or hidden states.
- **Self-distillation:** A model or earlier checkpoint teaches another training stage.
- **Sequence distillation:** A teacher generates target sequences for a student.

## Practical workflow

1. Train or select a validated teacher.
2. Ensure teacher and student outputs are aligned.
3. Choose temperature and loss weights on validation data.
4. Train the student with labels and teacher signals.
5. Compare against a student trained without distillation.
6. Measure latency, memory, throughput, and task quality on target hardware.

## Common pitfalls

- A poor teacher can transfer its errors.
- Teacher and student tokenization or label spaces may not align.
- Excessive distillation weight can suppress learning from labels.
- A student may match teacher outputs without matching real-world performance.
- Benchmarking only parameter count ignores runtime and memory behavior.

## Practice

Distill a small image classifier from a larger one. Sweep two temperatures and several alpha values. Compare accuracy, calibration, CPU latency, and model size.

## References

- Hinton, Vinyals, and Dean, [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)
- [PyTorch knowledge distillation tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

**Key takeaway:** Distillation is a measured compression trade-off: evaluate the student on the real task and target hardware, not only its agreement with the teacher.
