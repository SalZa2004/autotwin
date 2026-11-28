---
name: controller-sysid
description: Use when making a digital twin's arms follow commands like the real ones - replicating the real controller (PD gains, gravity compensation, force limits), command and sensor delays, payloads, joint friction and passive springs, identified from logged data.
---

# Controller System Identification

## Overview

A policy commands targets; the controller decides where the arm actually goes. Replicate the real controller's
structure first, then identify the physical parameters it acts on from free-space logs. Don't tune gains until the
log fits: a near-perfect follower in free space is far too stiff in contact.

## When to Use

- The sim arm lags, overshoots or sags compared with the logged state.
- Near-surface motions differ (fingertips lower or higher than real).
- Grasp squeeze or stall behaviour differs.

## Agent Algorithm

1. **Copy the real controller's structure**
   - Gains per joint, gravity compensation (and its factor), friction compensation, gripper force limiting, all from
     the cell's controller config.
   - Gravity compensation belongs to the robot's own controller, so check the user's rules allow it (`twin-scoping`).

2. **Measure delays**
   - Command -> state lag: cross-correlate the logged action and state per joint (frames at the control rate).
   - Apply it as a command delay in the sim; record it and allow overriding it per run.

3. **Identify the arm in free space**
   - Drive the sim with logged commands on contact-free windows (fingertips well above surfaces).
   - Fit link mass scales, payloads (e.g. wrist cameras), joint friction and delay; hold out runs.
   - Report the per-joint rms error and the fingertip height error.

4. **Near-surface check**
   - Repeat on windows close to the table. A systematic sag there (e.g. cable bundles) can need a passive spring on
     a joint, fitted with high and low windows weighted equally.
   - Keep it opt-in until a closed-loop check says it helps.

5. **Gripper**
   - Squeeze: real force limit vs sim position-driven force.
   - Stall width on the real object vs the sim's.
   - Don't change the opening map to explain a stall.

6. **Verify**
   - Held-out tracking metrics; overlay plots of joint traces; fingertip height near the surface.
   - Closed-loop effect on at least one policy before making a change the default.

## Quick Reference

| Symptom | Look at |
|---|---|
| Lag on every joint | Command delay |
| Sag in free space | Gravity compensation factor, link masses, payload |
| Sag only near the table | Passive spring or cable effect |
| Harsh contacts | Gains too stiff (a fit hitting its bounds) |
| Gripper stalls at the wrong width | Force limit or squeeze model, finger compliance |

## Stop Gates

- Fitted parameters at their search bounds.
- Free-space fit good but held-out runs worse.
- A proposed term (feedforward, assistive force) that the user's rules forbid.

## Common Mistakes

- **Raising gains until the log is tracked:** a perfect follower in free space is far harsher in contact than the
  soft real arm.
- **Fitting on contact windows:** contact contaminates the identification.
- **Forgetting the delay** when comparing sim and real traces.
- **Making a fitted change the default without a closed-loop check.**
