# Optical Flow and Motion Estimation

Optical flow estimates apparent pixel motion between consecutive images. It is widely used in video analysis, tracking, stabilization, robotics, and motion-aware vision systems.

## 1. Brightness constancy

A classic assumption says a moving point keeps approximately the same brightness:

\[
I(x,y,t)\approx I(x+u\Delta t,y+v\Delta t,t+\Delta t).
\]

Using a first-order Taylor approximation gives:

\[
I_xu+I_yv+I_t=0,
\]

where \((u,v)\) is the flow vector. This is one equation with two unknowns—the aperture problem—so additional spatial or learned constraints are required.

## 2. Classical approaches

- **Lucas-Kanade:** assumes locally similar motion in a small window; often used for sparse feature tracking.
- **Farneback:** estimates dense flow using polynomial expansion.
- **Pyramids:** solve coarse-to-fine to handle larger displacement.

Modern neural methods learn flow from data and can handle more complex motion, but may be expensive and sensitive to domain shift.

## 3. OpenCV example

```python
import cv2

cap = cv2.VideoCapture("clip.mp4")
ok, previous = cap.read()
if not ok:
    raise RuntimeError("Could not read first frame")
prev_gray = cv2.cvtColor(previous, cv2.COLOR_BGR2GRAY)

while True:
    ok, frame = cap.read()
    if not ok:
        break
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    flow = cv2.calcOpticalFlowFarneback(
        prev_gray, gray, None,
        pyr_scale=0.5, levels=3, winsize=15,
        iterations=3, poly_n=5, poly_sigma=1.2, flags=0
    )
    # flow[y, x] contains horizontal and vertical displacement
    prev_gray = gray
cap.release()
```

Install OpenCV with `pip install opencv-python`.

## 4. Evaluation

Endpoint error compares predicted and ground-truth vectors:

\[
EPE=\frac{1}{N}\sum_p\|\hat f(p)-f(p)\|_2.
\]

Also inspect errors around motion boundaries, occlusions, low-texture regions, and fast motion. Dataset-specific metrics and protocols matter.

## 5. Pitfalls

- Camera motion can dominate object motion.
- Occluded pixels have no visible correspondence.
- Brightness changes violate brightness constancy.
- Flow is apparent image motion, not automatically true 3D motion.

## References

- OpenCV optical-flow documentation: https://docs.opencv.org/4.x/dc/d6b/group__video__track.html
- Middlebury optical flow benchmark: https://vision.middlebury.edu/flow/

**Practice:** visualize dense flow on a short clip and compare it with sparse Lucas-Kanade tracks.
