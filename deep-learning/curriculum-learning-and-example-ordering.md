# Curriculum Learning and Example Ordering

Curriculum learning changes the order or difficulty of training examples. Instead of presenting every example uniformly from the start, a training procedure may begin with easier examples and gradually introduce harder ones.

## 1. Core idea

Let each training example have a difficulty score \(d(x)\). A curriculum defines which examples are eligible at training step \(t\), for example:

\[
D_t=\{(x,y):d(x)\leq \tau(t)\},
\]

where the threshold \(\tau(t)\) increases over time. This is a training strategy, not a guarantee of better generalization.

## 2. Ways to define difficulty

- Sequence length or number of objects in an image.
- Noise level or occlusion.
- Teacher-model confidence or loss.
- Human-provided difficulty labels.
- Task-specific complexity, such as increasingly long reasoning chains.

A self-paced method can use the model's current loss to select examples; a curriculum may use a predefined schedule.

## 3. Practical experiment design

1. Establish a shuffled-data baseline.
2. Define difficulty using training data only.
3. Keep validation and test distributions representative of deployment.
4. Compare fixed, gradual, and randomized schedules.
5. Track convergence speed, final task metrics, and subgroup performance.
6. Repeat across seeds.

Pseudo-code:

```python
for epoch in range(num_epochs):
    threshold = schedule(epoch)
    eligible = [ex for ex in train_data if ex.difficulty <= threshold]
    train_one_epoch(model, eligible)
    evaluate_on_unchanged_validation_set(model)
```

The schedule and difficulty calculation must be specified precisely for reproducibility.

## 4. When it can help

- Tasks with a meaningful progression of complexity.
- Noisy labels where easy/high-confidence examples can stabilize early learning.
- Long sequences or structured prediction problems.
- Educational or multi-stage tasks with natural prerequisite structure.

## 5. Failure modes

- The difficulty score may encode bias or correlate with unwanted features.
- Training only on easy examples can cause distribution mismatch.
- A teacher's confidence may reinforce its own mistakes.
- The schedule adds hyperparameters and can make comparisons unfair.

## Further reading

- Bengio et al., *Curriculum Learning* (ICML 2009): https://doi.org/10.1145/1553374.1553380

**Practice:** compare random ordering with a length-based curriculum for a sequence classification task. Keep the same examples and total optimizer steps in both runs.
