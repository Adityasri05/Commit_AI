# Contrastive Vision-Language Pretraining with CLIP

## Learning a shared embedding space

Contrastive vision-language models learn representations that place matching image-text pairs near each other and mismatched pairs farther apart. This enables zero-shot classification by comparing an image embedding with text descriptions of candidate classes.

A dual encoder has:
- an image encoder \(f(I)\);
- a text encoder \(g(T)\);
- a similarity function, commonly cosine similarity after normalization.

The encoders run independently, so image and text embeddings can be precomputed for retrieval.

## Contrastive objective

For a batch of \(N\) matching image-caption pairs, compute similarity logits

\[
s_{ij}=\frac{f(I_i)^T g(T_j)}{\tau}
\]

where \(\tau\) is a learned or configured temperature. The training objective applies cross-entropy in both directions: image-to-text and text-to-image. Diagonal pairs are positives; other batch pairs are treated as negatives.

This assumes other examples in the batch are not actually valid captions for the same image. False negatives can make training harder.

## Zero-shot classification

For class labels, construct prompts such as “a photo of a {label}”. Encode the prompts and compare them with the image vector. The highest similarity is the model's prediction.

Prompt wording, class descriptions, and class imbalance can materially change results. Zero-shot does not mean unbiased or universally reliable.

## Practical evaluation

- Use a held-out dataset with a clear split.
- Compare prompt templates and report the exact templates.
- Measure top-1 accuracy and per-class performance.
- Evaluate distribution shifts, unusual viewpoints, and underrepresented groups.
- For retrieval, report Recall@k in both image-to-text and text-to-image directions.
- Check for benchmark contamination and near-duplicate images.

## Limitations

CLIP-style models can inherit web-data stereotypes, struggle with counting and fine spatial relations, and be sensitive to prompt phrasing. Similarity scores are not calibrated probabilities. A high score does not establish that every detail in a caption is true.

## Practice

Build a small image search demo. Precompute image embeddings, encode a user text query, rank by cosine similarity, and inspect false matches. Add a prompt-template comparison for zero-shot classification.

## References

- [Radford et al. (2021), Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020)
- [OpenAI CLIP repository](https://github.com/openai/CLIP)
