---
name: open-loop-replay
description: Use after the robot, cameras, layouts and objects exist, to replay real episodes' logged commands in a digital twin and measure whether the same motions produce the same object outcomes - the twin's first end-to-end test, independent of any policy.
---

# Open-Loop Replay

## Overview

Replaying the real commands removes the policy from the loop. If the real motion picks the object in the real cell
but not in the sim, the gap is in the scene (layout, calibration, contact), not in how a policy reacts to the sim.
Replays are also the cheapest way to tune staging offsets and contact parameters against real outcomes.

## When to Use

- The first end-to-end check of a twin.
- After any calibration or layout change.
- To separate scene gaps from policy-behaviour gaps.

## Agent Algorithm

1. **Choose the episodes:** real episodes with layouts, start states and outcome labels.
   Start with the agreed scope (e.g. 5).

2. **Replay**
   - Drive the sim controller with the logged commands (with the identified delay), from the episode's start state
     and layout.
   - If the rules allow offline-planned commands near objects, enforce their bounds in code (assert, never warn).
     Every other frame plays the log unchanged.

3. **Measure tracking:** sim joints vs logged state per joint (rms, lag). Contact-free windows should track closely;
   if not, go back to `controller-sysid`.

4. **Measure outcomes**
   - Per episode: did the sim reproduce the real pick, removal and placement?
   - A confusion table of sim vs real per stage.
   - At the real grasp time: the fingertip pads' position against the object.

5. **Diagnose systematic offsets**
   - A constant pad-to-object vector across episodes is calibration (camera, bases, joint zeros) or staging.
   - Separate per arm and per object: different vectors point to different causes.
   - Fit staging offsets on the measured median, not on replay success.

6. **Record**
   - A table per variant tried (offset, friction...), with every column, including the ones that didn't improve.
   - Side-by-side videos for a few episodes.

## Stop Gates

- Tracking on contact-free windows is poor.
- Offline-planned commands would exceed the allowed bounds.
- The real outcome labels are missing.

## Common Mistakes

- **Optimising replay success** instead of fitting the measured quantity.
- **Treating "holds" in the log as grasps:** policies pause the gripper while hovering. Require proximity to the object
  and a sustained stall, and confirm on the video.
- **Replaying from sampled or random layouts** instead of the real ones.
- **Reading a constant offset as contact noise.**
