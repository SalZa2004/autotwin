---
name: scene-layout-reconstruction
description: Use when reconstructing a digital twin's room (table, mats, walls) per recording period, and each real episode's start layout (object poses, arm state) from its t = 0 frames, so the sim can rerun the real episodes.
---

# Scene and Layout Reconstruction

## Overview

To compare per episode, the sim must start where each real episode started: same room, same object poses, same arm
state. Rooms change between recording periods, so date every measurement.

## When to Use

- Building the room.
- Before any per-episode real-vs-sim comparison.
- A new real eval set, especially from another period or runtime.

## Agent Algorithm

1. **Room per period**
   - Table height, mat positions, gaps and seams, wall and strip geometry, from the fixed camera's t = 0 frames with
     the camera fixed (`camera-calibration`).
   - Fit each mat's edges and yaw with the robot masked out and the objects out of view.
   - Store the result as a dated scene override (e.g. `mats_<month>.json`) and use the one that matches each dataset's
     date.

2. **Object layouts per episode**
   - From the t = 0 fixed-camera frame: segment the object (colour or brightness against the mat), then fit its
     projected silhouette through the calibrated camera (grid over yaw, then local refinement of x, y, yaw), scored
     by IoU.
   - Record the IoU per episode, review low ones on a contact sheet, and keep the overlay sheets.
   - Re-measure after any camera recalibration.

3. **Arm state per episode**
   - Store each episode's t = 0 state in its layout record, in one canonical frame.
   - Convert from the dataset's own frame; see `robot-model-assembly`.

4. **Staging offsets**
   - If operators place objects from a prompt (a projected target), measure the systematic offset between the prompt
     point and where the objects really were, e.g. at real grasps.
   - Apply it as a calibrated constant, separate per object if they differ.

5. **Wire it into resets**
   - A per-run choice of layout file; each real eval set gets its own file.
   - A reset index maps to a real episode index; record both in every result.
   - Fail loudly when a record is missing a field (e.g. no stored start state); never fall back silently.

6. **Check**
   - Render the sim reset at t = 0 next to the real t = 0 frame for a sample of episodes, and show the user.

## Layout Record

```json
{"dataset": "<repo>", "how": "<method>",
 "episodes": [{"episode_index": 0, "<object>": {"xy": [x, y], "yaw": r, "iou": 0.86},
               "arm_state0": [14 values in the canonical frame]}]}
```

## Stop Gates

- Object segmentation fails on more than a few episodes.
- The dataset's room period is unknown.
- The layouts were measured through a camera calibration that has since changed.

## Common Mistakes

- **One room for all periods.**
- **Measuring layouts once and never again** after a camera refit.
- **Reusing one eval set's layouts for another policy's episodes.**
- **Leaving out the arm start state:** the objects are right but the robot isn't.
- **Silent fallbacks** to defaults when a scene override is empty or malformed: validate overrides, and print the
  applied scene in every run's metadata.
