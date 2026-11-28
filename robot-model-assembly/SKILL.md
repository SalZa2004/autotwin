---
name: robot-model-assembly
description: Use when building or fixing the robot part of a digital twin - the vendor model, base placement, joint zeros, state-frame conversions, gripper mapping and the start pose - before calibrating cameras or physics on top of it.
---

# Robot Model Assembly

## Overview

Everything else in the twin hangs off the robot: cameras ride on its wrists, grasps happen at its fingertips, layouts
are measured relative to it. Get the kinematics and the frames right before fitting anything to images.

## When to Use

- Starting the twin.
- Sim arm poses at logged states don't overlay the real frames.
- A new runtime or dataset with an unfamiliar state frame.

## Agent Algorithm

1. **Start from the vendor model**
   - Use the vendor's MJCF/URDF for the exact variant (motor, gripper, camera mount); record its version.
   - Load meshes with mesh processing on (merge vertices) before decimating visual meshes. A triangle soup tears
     apart under decimation; assert the bounds error stays under 0.5 mm.
   - Keep visual and collision geometry separate, and decimate only the visual.

2. **Place the bases**
   - Measure or fit the base poses: arm separation, yaw, height above the table.
   - For a rail or a shared mount, use the physical constraint (e.g. a straight rail) rather than leaving each
     base's pose free.

3. **Write the state-frame conversions** (from `twin-scoping`)
   - `to_normalized` / `from_normalized` (or whatever the runtimes use), with the trusted joint limits from the cell
     config.
   - Unit test: the rest pose of every dataset maps to the joint hard stop. If two datasets disagree at rest, find out
     whether that's a frame offset or a real pose difference: look at the t = 0 images side by side.

4. **Map the gripper**
   - Command units to finger opening (pad gap), fitted from real wrist frames over the whole range of openings.
   - Check stalls: a real gripper closing on an object stops at its force limit; that's squeeze, not geometry.

5. **Fit the joint zeros**
   - Fit small per-joint offsets on data the joints alone can't explain: arm silhouettes in a fixed camera, plus pad
     positions at real grasps cast through that camera.
   - Fit the camera jointly; see `camera-calibration`.
   - Hold out episodes. Report the silhouette error and the pad-to-object distance before and after.
   - **Don't fit wrist joint offsets to grasps alone:** grasp-fitted offsets fight the wrist-camera fit. Take the
     wrist offsets from the wrist-camera fit.

6. **Set the start pose per dataset**
   - The real t = 0 arm state is a recorded fact per episode.
   - With real layouts, start each sim reset at its own episode's t = 0 state.
   - Without real layouts, start at the median t = 0 of the runtime being simulated, never another runtime's.

7. **Check visually**
   - Render the sim at logged states (t = 0 and mid-episode) over the real fixed-camera frame, for several episodes and
     both arms.
   - Show the images to the user.

## Quick Reference

| Check | How |
|---|---|
| Frame sanity | Rest pose -> hard stop in every dataset |
| Base / zero fit | Silhouette edges + grasp pads, held-out episodes |
| Gripper map | Real wrist-frame finger gaps vs sim renders, 0-100 |
| Start pose | Per-episode t = 0 state; render vs real t = 0 frame |

## Stop Gates

- The rest pose maps to different joint angles in two datasets and the images don't explain it.
- Silhouette overlay is off by more than a few pixels after the fit.
- The vendor model variant doesn't match the real hardware.

## Common Mistakes

- **Treating the TCP site as the fingertip.** For clearance and straddling, use the fingertip geoms' lowest points.
- **Applying an offset twice** (e.g. both in the frame conversion and in the joint zeros).
- **Starting every policy from one runtime's rest pose.** A normalized-frame policy started 17° off its training start
  pose loses most of its grasps.
- **Leaving both bases free** when the hardware fixes their relation.
