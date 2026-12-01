# Continual Learning and Catastrophic Forgetting

A model trained on one task may need to learn new tasks or new data over time without losing useful knowledge from earlier tasks. **Continual learning** studies this setting.

A central challenge is **catastrophic forgetting**: after learning a new task, a neural network's performance on an earlier task can drop sharply because the same parameters are reused and updated.

## A simple example

Imagine a model that first classifies cats and dogs, then learns to classify cars and buses. If training on the vehicle dataset changes shared parameters too aggressively, the model may become good at vehicles but forget how to distinguish cats from dogs.

This differs from ordinary online learning, where the main goal may simply be to update a model as new observations arrive. Continual learning explicitly cares about retaining performance across a sequence of tasks or distributions.

## Common strategies

### Replay or rehearsal

Store a small, representative memory of earlier examples and mix them into new-task training. Replay is often effective, but it introduces storage, privacy, selection, and class-balance questions.

### Regularization

Penalize changes to parameters considered important for previous tasks. Elastic Weight Consolidation (EWC), for example, uses an estimate of parameter importance based on the Fisher information matrix.

The idea is to allow flexible parameters to adapt while discouraging large changes to parameters that matter for old tasks.

### Parameter isolation

Allocate separate adapters, heads, masks, or parameter subsets for different tasks. This can reduce interference, but model storage and routing complexity may grow as tasks accumulate.

### Knowledge distillation

Use outputs from an older model as a retention target while training on new data. Distillation can preserve selected behavior, but the old model may itself have blind spots.

### Data and representation design

Balanced sampling, shared pretraining, task-aware normalization, and careful learning rates can reduce forgetting. None guarantees retention.

## Measure both learning and forgetting

Do not report only the latest task's accuracy. Maintain a task-by-time performance matrix A, where A[i,j] is performance on task j after training through task i.

Useful summaries include:

- **Average accuracy:** average performance over tasks seen so far.
- **Forgetting:** decline in a previous task's best observed performance after later tasks.
- **Backward transfer:** how learning later tasks changes performance on earlier tasks.
- **Forward transfer:** whether earlier learning helps with a new task.

Define the exact convention for each metric because continual-learning papers do not always use identical formulas.

## Practical experiment design

1. Define a sequence of tasks or data periods.
2. Keep a fixed evaluation set for every task.
3. Train a single-task baseline and a sequential-learning baseline.
4. Add replay, regularization, or parameter isolation.
5. Evaluate every earlier task after each training stage.
6. Track memory, training time, and privacy constraints.
7. Report the accuracy-retention trade-off rather than only the final task score.

## Common pitfalls

- Randomly mixing all tasks and calling the result continual learning.
- Evaluating only on the most recent task.
- Using a replay buffer that leaks protected or sensitive examples.
- Comparing methods with different memory budgets without reporting them.
- Treating task identity as always available at inference time.
- Assuming a regularizer prevents forgetting under every distribution shift.

## Practice

Split a multi-class image dataset into several class-incremental tasks. Train sequentially, evaluate all classes after every task, and compare naive fine-tuning with a small replay buffer. Plot old-task accuracy as new tasks arrive.

## References

- [Kirkpatrick et al., Overcoming Catastrophic Forgetting in Neural Networks](https://arxiv.org/abs/1612.00796)
- [Avalanche: An End-to-End Library for Continual Learning](https://avalanche.continualai.org/)

**Key takeaway:** Continual learning is not just repeated fine-tuning. It requires measuring retention across tasks and balancing plasticity for new knowledge with stability for old knowledge.
