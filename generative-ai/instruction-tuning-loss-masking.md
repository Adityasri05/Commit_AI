# Instruction Tuning and Loss Masking

## What is instruction tuning?
Instruction tuning continues pretraining on examples formatted as instructions, context and desired responses. The objective teaches a model to follow task descriptions rather than merely continue arbitrary text.

A supervised example often looks like:
```text
<|system|>You are a helpful assistant.
<|user|>Explain binary search.
<|assistant|>Binary search repeatedly halves a sorted search interval...
```
Actual special tokens depend on the model's chat template.

## Why mask the prompt?
During causal language-model training, labels are often copied from input token IDs and shifted by one position. If the goal is to teach assistant responses, prompt tokens can be assigned the ignore index (commonly -100 in PyTorch cross entropy). The model still attends to the prompt; it simply receives no direct loss on those positions.

Conceptual example:
```python
labels = input_ids.clone()
labels[:prompt_length] = -100  # ignore prompt positions
loss = model(input_ids, labels=labels).loss
```
For batches, use the tokenizer's exact template boundaries and mask padding as well.

## Data quality checklist
- Use the model's official chat template.
- Keep role boundaries and end-of-turn tokens correct.
- Remove secrets, personal data and unsafe training examples where required.
- Deduplicate near-identical prompts and split by source/conversation to reduce leakage.
- Inspect truncation: never silently remove the answer or critical instruction.

## Evaluation
Hold out instruction families and sources, not just random rows. Evaluate task success, formatting, refusal behavior and regressions against a base-model baseline. Human review remains important for subjective tasks.

## Common mistakes
Masking the assistant answer instead of the prompt makes the learning signal disappear. Conversely, training on user prompt tokens may be intentional for some objectives, so masking is a design choice, not a universal rule.

## References
- Hugging Face TRL: https://huggingface.co/docs/trl/
- Transformers chat templates: https://huggingface.co/docs/transformers/chat_templating
