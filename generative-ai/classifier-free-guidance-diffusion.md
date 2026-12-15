# Classifier-Free Guidance in Diffusion Models

## What guidance changes

A diffusion model learns to denoise noisy samples. Conditional generation uses a condition c, such as a text embedding. Classifier-free guidance (CFG) combines conditional and unconditional model predictions to trade diversity for condition adherence without training a separate classifier.

A common parameterization is:

    epsilon_guided = epsilon_uncond + s * (epsilon_cond - epsilon_uncond)

Here s is the guidance scale. At s=0 the prediction is unconditional; larger values emphasize the condition. Implementations differ in prediction parameterization (noise, velocity or sample), so apply guidance consistently with the model and scheduler convention.

## Training intuition

During training, randomly drop the conditioning input for a fraction of examples. The model learns both conditional and unconditional denoising behavior. At sampling time, run both branches and combine their predictions.

## Sampling pseudocode

    uncond = denoiser(latents, timestep, null_condition)
    cond = denoiser(latents, timestep, text_condition)
    guided = uncond + guidance_scale * (cond - uncond)
    latents = scheduler.step(guided, timestep, latents)

This is conceptual pseudocode; exact APIs depend on the diffusion library. The two branches can sometimes be batched into one model call, but memory and scheduler details matter.

## Choosing the scale

- Low scale: more variation, weaker prompt adherence.
- High scale: stronger adherence in many settings, but potentially less diversity or more artifacts.
- Tune on a fixed prompt set and report quality, diversity, latency and safety outcomes rather than selecting by a few attractive samples.

## Pitfalls

- CFG does not guarantee factual correctness or safety.
- Very high guidance can cause oversaturation or degraded structure.
- Behavior depends on training-time condition dropout and the model's prediction type.
- Compare guidance values with identical seeds and scheduler settings.

## Further reading

- Ho and Salimans, Classifier-Free Diffusion Guidance.
- Hugging Face Diffusers documentation on guidance and schedulers.
