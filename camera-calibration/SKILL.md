---
name: camera-calibration
description: Use when calibrating a digital twin's cameras against the real cell - fixed and wrist camera poses, mounts, field of view, image latency, colour, and the exact image pipeline the policy sees.
---

# Camera Calibration

## Overview

A vision policy sees the cell only through its cameras, so a few degrees of camera error can move a policy's grasp by
centimetres. Calibrate each camera on what it actually constrains, and check every camera at the policy's input size.

## When to Use

- New twin, or the room or camera mounts changed.
- Sim and real frames don't overlay.
- A policy behaves differently in the sim with one particular camera (see `sim-gap-diagnosis`).

## Agent Algorithm

1. **Match the pipeline before the pose**
   - Find the resolution each real camera captures, how each runtime resizes it (crop, letterbox or squash), and the
     codec.
   - Make the sim render at the capture size and apply the same resize, so the field of view matches by construction.
   - Read the real recordings' resolution from each dataset's metadata; it can differ by runtime.

2. **Fixed camera pose** (x, y, z, yaw, pitch, roll, fovy)
   - Loss: distance from sim edges (segmentation boundaries, robot links, room geoms) to real Canny edges, capped per
     pixel, at known robot states.
   - Include features near the work surface (mat edges, arm links near the mat). Links far above the mat let
     position and rotation trade off.
   - Fit jointly with the base poses and joint zeros when grasp pads at real grasps are available; see
     `robot-model-assembly`.
   - Hold out frames and report the edge distance in pixels.

3. **Wrist camera mounts**
   - The fingers ride on the same body as the wrist camera, so their place in the wrist image depends only on the
     mount, lens and opening. **Fit the mount to the fingers first** (frames where the fingers are alone and still,
     across openings).
   - Then check the room and objects in the same view. A residual there is arm kinematics (a joint zero), not the
     mount; record it rather than bending the mount to hide it.

4. **Field of view** from the datasheet at the capture aspect ratio, refined with a prior; don't fit it freely.

5. **Latency** per camera: cross-correlate image motion with joint speed in teleop episodes. Serve each sim frame
   that many ms old, with the joint state current.

6. **Colour and look**
   - Per-camera, per-channel tone curves from histogram matching at matched states, fitted on the same kind of data
     the policy will see (eval frames, not old teleop) and at the policy's input size.
   - Textures, seams, lighting: measure each at the policy input (e.g. seam contrast, mean and percentile luma) before
     and after.
   - Validate any appearance default on a closed-loop policy before adopting it.

7. **Check**
   - Overlays and blends for every camera at several states, plus held-out metrics.
   - After any change in kinematics, update the camera poses (`mj_camlight` after `mj_kinematics`) before
     rendering.

## Quick Reference

| Camera | Fit on | Check on |
|---|---|---|
| Fixed / top | Room and link edges, grasp pads | Held-out frames, mat edges |
| Wrist | Fingers (mount), then room and objects (arm) | Object overlay before real grasps |
| All | Latency from motion cross-correlation | Policy-input-size comparisons |

## Stop Gates

- The runtime's resize or crop isn't known.
- A fitted parameter sits at its search bound.
- Overlays agree on the fit frames but not on held-out ones.

## Common Mistakes

- **Fitting the mount to the room** and hiding an arm-kinematics error (the fingers then sit tens of px off).
- **Assuming 4:3 and 16:9 recordings share a field of view** without checking the capture and resize path.
- **Rendering after moving the robot without updating camera poses** (IoU of 0, silently).
- **Judging realism by eye at full resolution** instead of at the policy's input.
- **More than one offscreen renderer per process** (EGL corruption in MuJoCo).
