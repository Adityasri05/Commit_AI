# Prompt Tuning and Prefix Tuning for LLMs

Prompt tuning and prefix tuning are parameter-efficient fine-tuning (PEFT) methods. Instead of updating every pretrained model weight, they learn a small set of continuous vectors that condition the frozen model.

These methods are related to LoRA, but they modify the model's conditioning context rather than learning low-rank updates to selected weight matrices.

## Soft prompt tuning

Prompt tuning prepends a sequence of trainable virtual-token embeddings to the input embedding sequence. These vectors are optimized during training; they are not ordinary words and do not need to correspond to token IDs in the tokenizer vocabulary.

For a frozen model with input embeddings X, a soft prompt P is prepended:

    model_input = [P; X]

Only P is trained. The pretrained Transformer weights remain frozen.

## Prefix tuning

Prefix tuning learns continuous prefix representations that influence attention at multiple Transformer layers, commonly by providing trainable key/value prefix states. This lets the learned prefix affect deeper layers without inserting ordinary text tokens.

The original method uses a reparameterization network in some configurations to make prefix optimization easier. Implementation details differ across architectures and PEFT libraries.

## How they differ from LoRA

| Method | Trainable component |
|---|---|
| Prompt tuning | Virtual token embeddings at the input |
| Prefix tuning | Learned prefix states used across Transformer layers |
| LoRA | Low-rank updates attached to selected weight matrices |

All can reduce trainable parameter count, but their capacity, memory use, task performance, and architecture compatibility differ. No method is guaranteed to match full fine-tuning.

## Hugging Face PEFT configuration sketch

The exact model and tokenizer identifiers, task type, and virtual-token count must match the chosen architecture.

~~~python
from peft import (
    PromptTuningConfig,
    PrefixTuningConfig,
    TaskType,
    get_peft_model,
)

# base_model is a pretrained causal language model.
prompt_config = PromptTuningConfig(
    task_type=TaskType.CAUSAL_LM,
    num_virtual_tokens=20,
    tokenizer_name_or_path=base_model_id,
)
prompt_model = get_peft_model(base_model, prompt_config)
prompt_model.print_trainable_parameters()

# For a separate fresh base-model instance:
prefix_config = PrefixTuningConfig(
    task_type=TaskType.CAUSAL_LM,
    num_virtual_tokens=20,
)
prefix_model = get_peft_model(fresh_base_model, prefix_config)
prefix_model.print_trainable_parameters()
~~~

This is a configuration sketch: install compatible Transformers and PEFT versions, load a separate pretrained model for each experiment, and verify that the architecture supports the selected PEFT method.

## When to consider them

- Prompt tuning is attractive when a very small trainable parameter set is important and the model is compatible.
- Prefix tuning can provide conditioning at multiple layers and may offer more expressive control than input-only soft prompts.
- LoRA is often a practical baseline because many model architectures and tooling ecosystems support it well.

Use a prompt-only baseline first. Then compare PEFT methods on the same train/evaluation split and compute budget.

## Evaluation checklist

- Record the exact base-model and tokenizer revisions.
- Count trainable parameters and measure peak memory.
- Compare task quality against prompt-only and, where feasible, LoRA.
- Test multiple prompt lengths rather than assuming a larger prefix is better.
- Evaluate out-of-domain inputs and failure cases.
- Save adapter configuration with the base-model reference.

## Common pitfalls

- Confusing continuous virtual tokens with natural-language prompt text.
- Reusing the same model instance after attaching multiple adapters in an experiment.
- Assuming every architecture supports prefix tuning identically.
- Evaluating only training loss.
- Forgetting to ship the adapter configuration and compatible base-model revision.

## Practice

Choose a small causal language model and a narrow formatting task. Compare prompt-only prompting, prompt tuning, prefix tuning, and LoRA where supported. Report quality, trainable parameters, training time, and inference latency.

## References

- [Lester et al.: The Power of Scale for Parameter-Efficient Prompt Tuning](https://arxiv.org/abs/2104.08691)
- [Li and Liang: Prefix-Tuning](https://arxiv.org/abs/2101.00190)
- [Hugging Face PEFT documentation](https://huggingface.co/docs/peft/index)

**Key takeaway:** Prompt tuning learns input-level virtual tokens; prefix tuning learns conditioning states across layers. Compare them empirically with LoRA and a prompt-only baseline.
