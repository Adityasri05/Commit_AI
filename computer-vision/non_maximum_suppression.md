# Non-Maximum Suppression (NMS)

Object detectors often predict multiple overlapping boxes for the same object. Non-Maximum Suppression removes redundant boxes while retaining high-confidence candidates.

## Greedy NMS algorithm

Given boxes and confidence scores:

1. Sort candidates by descending score.
2. Select the highest-scoring box and keep it.
3. Compute its intersection-over-union (IoU) with remaining boxes.
4. Suppress boxes whose IoU exceeds threshold \(\tau\).
5. Repeat until no candidates remain or a detection limit is reached.

For boxes (A,B), (IoU=|A\cap B|/|A\cup B|). A lower threshold suppresses more overlapping boxes; a higher threshold retains more.

## Practical pseudocode

```python
def nms(boxes, scores, iou_threshold):
    order = scores.argsort(descending=True)
    keep = []
    while len(order):
        i = order[0]
        keep.append(i)
        if len(order) == 1:
            break
        rest = order[1:]
        ious = box_iou(boxes[i].unsqueeze(0), boxes[rest])[0]
        order = rest[ious <= iou_threshold]
    return keep
```

Here `box_iou` should use a tested implementation such as `torchvision.ops.box_iou`; production code must also handle empty inputs, device placement and class-aware filtering.

## Variants

- **Class-aware NMS:** suppress only boxes of the same predicted class.
- **Class-agnostic NMS:** suppress overlaps regardless of class; useful in some pipelines but can remove legitimate adjacent objects of different classes.
- **Soft-NMS:** decays scores instead of immediately deleting overlapping boxes.
- **Batched NMS:** processes multiple classes/images efficiently.

## Tuning and evaluation

NMS threshold is not the detector's confidence threshold. Tune both on validation data, evaluate mAP across IoU thresholds, and inspect crowded scenes. Use the same post-processing settings when comparing model checkpoints.

## Pitfalls

Greedy NMS is order-dependent and may suppress nearby real objects. Very high thresholds leave duplicates; very low thresholds hurt crowded-object recall. Modern detectors may use alternatives such as learned or end-to-end set prediction.

## References

- [Torchvision NMS API](https://pytorch.org/vision/stable/generated/torchvision.ops.nms.html)
- Bodla et al., [Soft-NMS](https://arxiv.org/abs/1704.04503).