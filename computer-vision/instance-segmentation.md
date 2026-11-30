# Instance Segmentation

Instance segmentation assigns a class and a separate pixel mask to every detected object. It combines object detection with semantic segmentation while preserving the identity of individual objects.

## Related tasks

- Classification assigns labels to an image.
- Detection predicts boxes and classes.
- Semantic segmentation assigns a class to each pixel; two cars share one class mask.
- Instance segmentation predicts a distinct mask for each car.
- Panoptic segmentation unifies semantic regions and object instances.

## Model design

Mask R-CNN is a classic two-stage approach: propose regions, classify and refine boxes, then predict a mask per region of interest. One-stage and query-based models predict instances more directly. Choose based on latency, accuracy, object density, and hardware.

Each image needs class IDs, boxes, and one mask per instance. Masks may be polygons or run-length encodings. Apply geometric transforms consistently to image, boxes, and masks; resizing only the image corrupts labels.

## Evaluation

COCO-style mask AP averages precision across IoU thresholds from 0.50 to 0.95. Report box AP separately. Also inspect per-class AP, small/medium/large object performance, mask IoU, recall, latency, and memory.

IoU(A,B) = area(A intersection B) / area(A union B)

A good box does not guarantee a good mask; evaluate masks directly.

## Workflow and pitfalls

Audit annotations and class imbalance. Split by video, patient, or source when related images could leak across partitions. Fine-tune a pretrained model, apply synchronized augmentation, and inspect overlays on held-out scenes.

Watch for empty masks, invalid polygons, class-ID indexing errors, crowd-region handling, and reporting only aggregate AP while rare classes fail.

References: He et al., Mask R-CNN (2017); COCO evaluation; https://pytorch.org/vision/stable/models.html
