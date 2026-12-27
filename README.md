# GlideKF

**Steadier boxes for single-target tracking.** GlideKF takes detection boxes and confidence scores and stabilizes the center of one target. It runs on a CPU without image features or retraining.

**Research preview.** The implementation is not yet public. [Release plan](#release-plan) · [Motion response](#motion-response) · [Results](#results) · [Occlusion recovery](#occlusion-recovery) · [Paper](#paper)

<picture>
  <source media="(max-width: 680px)" srcset="media/jitter-mobile.webp">
  <img src="media/jitter.webp" width="100%" alt="Center paths for a pedestrian in UAV123. The orange Raw path jumps vertically more often than the teal GlideKF path. Both are compared with the same annotated motion.">
</picture>

**Walking in a group · UAV123.** Each panel traces the predicted box center. The white cross marks the annotated center at the current frame. The plots below compare horizontal and vertical positions on the original timeline. No frames are shifted.

In this example, mean residual jitter falls **44.9%**, from 3.77 to 2.08 px/frame. Mean center error falls from 4.48 to 4.38 px. Both methods stay on the same person (IoU ≥ 0.5 in all 65 frames).

## Motion response

**Changing direction · OTB100.** The annotated center reaches its rightmost position at frame **681**. Raw ties at 681 and 682. GlideKF peaks at **682**, one frame after the annotation. This is one turn, not an estimate of typical delay.

<picture>
  <source media="(max-width: 680px)" srcset="media/turn-mobile.webp">
  <img src="media/turn.webp" width="100%" alt="On Human6, the GlideKF center reaches its rightmost position one frame after the ground truth. The two lower plots show horizontal and vertical position by frame.">
</picture>

Here residual jitter falls **23.7%**, from 4.99 to 3.81 px/frame. Mean center error changes from 4.73 to 4.56 px.

These animations plot measured trajectories from `group1_4` (frames 66–130) and `Human6` (637–701), selected for sustained jitter reduction. Both play at 12.5 fps. The two methods share the same scale and the same detections within each example.

**Steadier does not always mean more accurate.** In another UAV123 example, `car6_2` (1219–1283), the stabilized box often extends below the car. Jitter falls 71.2%, but mean center error increases from 31.47 to 38.73 px.

## Results

Compared with Raw, default GlideKF reduced mean residual jitter by **39% on OTB100** and **80% on UAV123**, with a small decrease in Success on both benchmarks.

<p><img src="media/otb.png" width="49%" alt="OTB100: jitter versus Success for 14 settings. GlideKF reduces jitter by 39% compared with Raw."> <img src="media/uav.png" width="49%" alt="UAV123: jitter versus Success for 14 settings. GlideKF reduces jitter by 80% compared with Raw."></p>

**Left is steadier. Higher means better overlap.** Each panel compares 14 settings. Axis ranges differ between datasets.

| Dataset | Method | Residual jitter ↓ | Success ↑ | Precision @ 20 px ↑ |
| :--- | :--- | ---: | ---: | ---: |
| OTB100 | Raw | 5.78 | 0.790 | 0.940 |
| OTB100 | **GlideKF** | **3.51** | 0.777 | 0.935 |
| UAV123 | Raw | 12.65 | 0.725 | 0.879 |
| UAV123 | **GlideKF** | **2.50** | 0.718 | 0.874 |

**Residual jitter** is the magnitude of the difference between predicted and annotated center displacement, in pixels per frame. We average over frame pairs in each sequence, then over sequences. UAV123 uses successive annotated frames. A constant position offset can still give low jitter.

**Evaluation.** Each benchmark uses a YOLO11-s detector fine-tuned on that benchmark. After initialization, Raw takes the highest-scoring detection or holds its last box if no detection is available. GlideKF uses the same detections with the default setting, `k=0`. Percentages use unrounded values.

## Occlusion recovery

**OTB100 · Jogging-1.** When a pole hides the target, Raw switches to another runner. GlideKF recovers the original target. At frame 85 the overlap with the original target is **0.90** for GlideKF and **0.00** for Raw.

![Overlap with the original runner in frames 44 to 108. GlideKF recovers after the occlusion while Raw has no overlap at frame 85.](media/recovery.png)

## How it works

GlideKF predicts the next position, rejects unlikely candidates and adjusts how much it trusts a measurement based on the spread of nearby boxes. It predicts through short detection gaps. After a longer loss, it holds the last stable output while a new match is confirmed. A similar distractor can still pass the gate.

## Release plan

The code will be released here upon publication. This preview contains only the project description and figures.

- [ ] GlideKF implementation
- [ ] Evaluation scripts for OTB100 and UAV123
- [ ] Cached detection streams used in the OTB100 and UAV123 evaluations

The industrial recordings are confidential and will not be released. For questions, please open an issue.

## Paper

**GlideKF: Stable Position Measurement of a Single Target From Object Detections**

Jinpeng Zhang, Nanlin Kuang, and Quan Liang  
School of Computer and Data Science, Fujian University of Technology

**Benchmarks**

- OTB100: Y. Wu, J. Lim, and M.-H. Yang. *Object Tracking Benchmark*. IEEE TPAMI, 2015.
- UAV123: M. Mueller, N. Smith, and B. Ghanem. *A Benchmark and Simulator for UAV Tracking*. ECCV, 2016.
