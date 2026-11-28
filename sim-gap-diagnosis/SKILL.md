---
name: sim-gap-diagnosis
description: Use when a policy (or replay) succeeds on the real cell but not in the digital twin, or the reverse, to bisect the cause one factor at a time - model loading, start state, layouts, cameras, per-arm behaviour, grasp offsets, physics - with recorded null results.
---

# Sim Gap Diagnosis

## Overview

A large gap usually has one dominant cause hiding behind several plausible ones. Work from the cheapest, most
decisive checks to the expensive ones. Change one factor per experiment and keep a ledger of what was ruled out.

## When to Use

- A policy's sim success is far from its real success.
- One policy family collapses in the sim while others don't.
- One arm, stage or task fails disproportionately.

## Agent Algorithm

Keep a ledger: hypothesis, test, result, verdict (`ruled out` / `confirmed` / `partial`), evidence path.

1. **Is it the model?** Run the policy action check (`policy-in-the-loop`). Check config migration, dtype and the
   processors.

2. **Is it the start?**
   - Compare the sim's t = 0 arm state and layout with the real t = 0 frame, per policy's own dataset.
   - Compare the first commands: sim first action vs real first action.

3. **Where does it diverge?**
   - Per-stage rates; divergence over time (first second the trajectories part).
   - Per arm: which arm acts first, real vs sim, per episode.

4. **Where do grasps land?**
   - At each first gripper close, the gripper position relative to the object: real (forward kinematics of the
     logged state at the close) vs sim, per arm.
   - Run it for every policy:
     - a shift shared by all policies points to calibration or the scene;
     - a shift in some policies only points to what those policies use differently (cameras, state).

5. **Is it what the policy sees?**
   - **Camera swap:** replace one sim camera with the real frame at matched moments and see which camera moves the
     actions.
   - **At close range:** the same, in the moments just before real grasps.
   - **Look variants:** textures, contrast, codec, materials, one at a time.
   - **View fit:** fit the sim camera (or the arm joint behind it) to real frames of approaches, with the object
     fixed. Then map a camera rotation to the joint offset that would produce it.

6. **Is it physics?** Only once the above are clean: capture-rate tests from real approaches; see `contact-physics`.

7. **Confirm closed loop**
   - Apply the candidate fix as a run override.
   - Rerun the affected policies and the unaffected ones; check grasp offsets and success move as predicted.
   - Record the result whether or not it helped.

## Quick Reference

| Finding | Points to |
|---|---|
| Action check fails | Checkpoint loading or preprocessing |
| First action differs at t = 0 | Start state or frame conversion |
| All policies' grasps shifted alike | Camera / base / layout calibration |
| Only some policies' grasps shifted | What those policies rely on (a camera view, the state) |
| One arm fails | That arm's wrist camera or joint zeros |
| Grasps land, objects slip | Contact (rare, so check last) |

## Stop Gates

- An experiment changes more than one factor.
- A cluster test's applied overrides weren't verified in the run metadata.
- A proposed fix breaks the user's rules.

## Common Mistakes

- **Jumping to appearance or physics** before checking the start state and the model.
- **Unverified runs:** for example, a job whose scene override came out empty because the login node lacked a
  library. Read back the applied config from the run's output before interpreting it.
- **Dropping null results** from the write-up.
- **Fixing the symptom in the camera mount** when the fingers say the arm is off.
