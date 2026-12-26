# Compositional Consistency Tests for Video Editing Models

## Beyond judging one output at a time

Video editing instructions often describe relationships between edits, not just a desired final frame. Examples include "make no change", "apply this edit twice", or "undo the previous edit". A model may produce a visually attractive clip for each isolated prompt yet fail these relationships.

Compositional evaluation tests whether a sequence of edits obeys defined algebraic and temporal expectations.

## Useful consistency properties

- **No-op identity:** an explicit no-op should preserve the source.
- **Idempotence:** applying the same idempotent instruction twice should not keep changing the result.
- **Undo consistency:** undo should restore the relevant prior state, within defined editing semantics.
- **Commutativity:** independent edits to separate regions should produce similar results regardless of order.
- **Locality:** an edit to one object should avoid unintended changes elsewhere.
- **Temporal persistence:** an edit intended to persist should remain consistent across the clip.

Not every natural-language edit is mathematically idempotent or commutative. Define the expected property for each instruction pair before scoring.

## Build a test suite

1. Select source clips with stable camera, lighting, and visible objects.
2. Write precise edit instructions and expected invariants.
3. Generate single edits and sequences of edits.
4. Compare output pairs using task-specific metrics and human review.
5. Track unintended changes outside the target region.
6. Evaluate temporal flicker, identity consistency, and motion continuity.
7. Keep source, prompts, model version, seed, and settings for reproducibility.

## Metrics

- Target edit success.
- Preservation of non-target regions.
- Temporal consistency and flicker.
- Object or identity consistency.
- Instruction-order sensitivity.
- Human preference, with blinded comparisons.

Pixel similarity alone is insufficient: a successful edit may intentionally change many pixels, while a subtle identity swap can preserve global similarity.

## Practical exercise

Use a short clip and a video editor that supports deterministic operations. Test a no-op, a color adjustment applied twice, and two independent region edits in both orders. Record which properties should hold and quantify deviations.

## Pitfalls

- Assuming all natural-language edits have algebraic properties.
- Using only frame-level scores and ignoring temporal artifacts.
- Comparing outputs with different random seeds without controlling variability.
- Failing to define the region that should remain unchanged.
- Treating subjective preference as a substitute for task correctness.

## References

- [VBench: Comprehensive Benchmark Suite for Video Generative Models](https://arxiv.org/abs/2311.17982)
- [FVD: A New Metric for Video Generation](https://arxiv.org/abs/1812.01717)

**Key takeaway:** Evaluate video editors on relationships between edits and across time, not only on isolated visual quality.