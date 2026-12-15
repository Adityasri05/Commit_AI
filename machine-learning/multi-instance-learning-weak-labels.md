# Multi-Instance Learning for Weakly Labeled Data

## The bag-label setting

In multi-instance learning (MIL), labels are available for groups (bags) of instances, but not for each instance. For example, a whole pathology slide may be labeled positive even though only a few image patches contain the finding. Treating every patch as positive creates noisy supervision.

## Common formulations

- Instance-space: predict each instance, then aggregate scores using max, mean or top-k pooling.
- Embedding-space: encode instances and pool their representations.
- Attention-based MIL: learn weights that emphasize informative instances.

For instance embeddings h_i, attention pooling computes a_i=softmax(g(h_i)) and z=sum_i a_i h_i. A bag classifier predicts from z. Attention weights can help inspect the model, but are not automatically faithful explanations.

## Implementation outline

1. Split by patient, customer or source entity before making bags to avoid leakage.
2. Encode instances with a shared feature extractor.
3. Aggregate variable-size bags using masked pooling or attention.
4. Train using bag labels and an appropriate class-imbalance strategy.
5. Evaluate at the bag level; use instance labels only when independently available.

## Pseudocode

    # H: [num_instances, hidden_dim]
    scores = attention_network(H).squeeze(-1)
    weights = scores.softmax(dim=0)
    bag_embedding = (weights[:, None] * H).sum(dim=0)
    bag_logits = classifier(bag_embedding)
    loss = cross_entropy(bag_logits[None, :], bag_label[None])

## Pitfalls

- Bags with many instances can dominate compute and memory.
- Max pooling is sensitive to one spurious high score.
- Attention pooling can hide interactions between multiple instances.
- Patient-level splitting is essential for medical imagery.
- A positive bag does not mean every instance is positive.

## Further reading

- Ilse, Tomczak and Welling, Attention-based Deep Multiple Instance Learning.
- Carbonneau et al., Multiple Instance Learning: A Survey of Problem Characteristics and Applications.
