---
name: contact-physics
description: Use when a digital twin's contacts misbehave - objects tunnel, explode, never seat, grasps slip or hold too well, knock-overs differ from real - or when moving physics to a GPU engine; covers solver settings, stability, grasp physics and the no-cheating rules.
---

# Contact Physics

## Overview

Contact is where the twin can silently cheat or silently fail. Every fix here must keep to the user's rules: objects
move only through solver contact, and nothing changes after t = 0. Before changing physics, show that physics
is the cause; many "physics" gaps are really policy-motion or calibration gaps.

## When to Use

- Instability (NaN, explosions, objects reset to their XML poses).
- Seating, slipping, toppling or knock-over rates differ from real.
- Moving to, or validating, a GPU engine.

## Agent Algorithm

1. **Make instability loud**
   - MuJoCo resets mjData to the model defaults on a NaN/Inf warning and carries on. Check for instability after
     every step or settle, stop the episode, mark it `unstable`, and leave it out of comparisons.
   - On GPU engines, check overflow bits every step (contacts, constraint rows), not only at the end, and size the
     buffers generously.

2. **Choose solver settings**
   - Record the timestep, integrator, cone type, impratio and noslip, and measure each one's speed cost.
   - Change one setting at a time, with a stability and outcome check after each.

3. **Grasp physics**
   - Before tuning, measure the capture rate of a sim close from real-like approaches: replay real approaches up to
     the close, then let the sim close.
   - If the capture rate is insensitive to friction, finger stiffness and force, the grasp isn't the gap: look at
     how the policy moves in the sim (`sim-gap-diagnosis`).

4. **Seating and toppling**
   - Probe the collision geometry first (`object-reconstruction`).
   - Then friction pairs; measure the real behaviour (e.g. topple counts from real videos) and fit to that.

5. **GPU parity**
   - Compare the GPU engine with the CPU on identical starts: outcome agreement and state drift.
   - Run every engine call that touches batched state on one stream: race conditions between streams appear only in
     a few percent of worlds.
   - GPU runs are bit-repeatable only in an exact mode; plan seeds accordingly.

6. **Audit against the rules**
   - Before merging, list every post-t0 write to model or state in the step loop. There should be none except
     actuator controls.

## Stop Gates

- A fix needs a post-t0 state or model change, a weld, an external force, or a collision exclusion.
- Unstable episodes are counted in a comparison.
- A physics change is proposed without evidence that physics is the cause.

## Common Mistakes

- **Stepping "until time t"** after a silent reset, and re-simulating the wrong scene.
- **Raising friction or force until a policy succeeds.**
- **Hiding a stream race with extra checks** that change the timing.
- **Blaming contact for what the policy's motion explains** (e.g. it commands the fingertips lower in the sim than in
  the real cell).
