# Human Pose Estimation and Keypoint Evaluation

Human pose estimation predicts anatomical keypoints—such as shoulders, elbows, hips, knees, and ankles—from images or video. The output is a structured skeleton rather than a single image label or bounding box.

Pose estimation is used in sports analysis, animation, accessibility research, ergonomics, and human-computer interaction. Applications involving people require careful privacy, consent, and context-specific safety review.

## Main problem settings

- **2D pose:** predicts keypoint coordinates in image space.
- **3D pose:** estimates coordinates in three-dimensional space, often from one or more cameras.
- **Single-person pose:** focuses on one person, commonly after a person detector finds a crop.
- **Multi-person pose:** detects and separates the keypoints belonging to multiple people.

## Common architecture families

### Top-down

1. Detect people.
2. Crop each person region.
3. Run a single-person keypoint model on each crop.
4. Map predicted keypoints back to the original image.

This can produce accurate poses but depends on person detection and may be slow when many people appear.

### Bottom-up

1. Predict keypoint candidates across the full image.
2. Associate keypoints into individual skeletons.

This avoids running a separate pose model for every person, but grouping keypoints correctly can be difficult in crowded scenes.

## Prediction representations

- **Heatmaps:** one spatial confidence map per keypoint; coordinates are decoded from peaks or a soft-argmax.
- **Direct coordinate regression:** predicts keypoint positions directly.
- **Part-affinity or grouping representations:** help associate joints into people in bottom-up systems.
- **Temporal models:** use information from neighboring frames to stabilize predictions.

A keypoint may also have a confidence score and a visibility or occlusion state. Missing or occluded joints should not automatically be treated as ordinary coordinate errors.

## Evaluation metrics

### Percentage of Correct Keypoints (PCK)

A keypoint is correct when its predicted distance from the ground truth is below a threshold normalized by a reference length, such as torso size or bounding-box size.

PCK is intuitive, but results depend on the normalization choice and threshold. Report both.

### Object Keypoint Similarity (OKS)

COCO-style evaluation uses OKS to account for keypoint localization error and person scale. A simplified form is:

\[
OKS =
\frac{\sum_i \mathbf{1}[v_i>0]\,
\exp\left(-d_i^2/(2s^2k_i^2)\right)}
{\sum_i \mathbf{1}[v_i>0]}
\]

Here d_i is the distance between predicted and ground-truth keypoint i, s is an object-scale term, k_i is a keypoint-specific tolerance, and v_i indicates whether the ground-truth keypoint is labeled as visible or labeled but occluded. Exact conventions follow the dataset evaluator.

Average Precision can then be calculated over OKS thresholds, similar in spirit to object detection AP.

### Other metrics

- **MPJPE:** mean per-joint position error, commonly used for 3D pose.
- **PCKh:** PCK normalized by head size in some pose benchmarks.
- **Per-joint error:** reveals whether wrists, ankles, or other joints are especially difficult.

Do not compare metrics across datasets without checking coordinate units, normalization, keypoint definitions, and visibility rules.

## Data and augmentation checks

- Keep image and keypoint transforms synchronized.
- Update coordinates after resizing, cropping, rotation, and flipping.
- Swap left/right keypoint labels when applying horizontal flips.
- Preserve visibility and occlusion labels.
- Avoid splitting adjacent video frames across training and test sets.
- Inspect annotations around truncation, occlusion, and unusual poses.

## Practice

Train or evaluate a small 2D pose model. Report PCK at two normalized thresholds and per-joint error. Visualize skeleton overlays for occluded people, cropped bodies, and crowded scenes.

## Common pitfalls

- Forgetting to transform keypoint coordinates when augmenting images.
- Flipping the image without swapping left and right joint labels.
- Comparing PCK scores that use different normalization rules.
- Treating invisible or unlabeled joints as ordinary ground-truth coordinates.
- Evaluating on near-duplicate frames from the training videos.
- Assuming pose coordinates reveal intent, emotion, or identity; they are geometric estimates, not reliable evidence of those traits.

## References

- [COCO Keypoint Evaluation](https://cocodataset.org/#keypoints-eval)
- [Simple Baselines for Human Pose Estimation and Tracking](https://arxiv.org/abs/1804.06208)
- [MMPose documentation](https://mmpose.readthedocs.io/)

**Key takeaway:** Pose estimation predicts structured keypoints, and evaluation depends on scale-aware localization, visibility conventions, and correct image-coordinate transformations.
