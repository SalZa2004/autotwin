---
name: task-definition
description: Use when adding a task to a digital twin - its objects, reset sampling, real-layout resets with per-episode start states, a per-tick grade that matches the operator's labels, stage bookkeeping and annotation files.
---

# Task Definition

## Overview

A task module owns only its objects and what is done with them; the robot, controller, cameras and room are shared. Its
grade must say "success" exactly when the operator would have. Its resets must reproduce real episodes on demand.

## When to Use

- New task on an existing twin.
- Sim grades disagree with the operator's labels.
- Real layouts or start states need to drive resets.

## Agent Algorithm

1. **Define the interface** (once per twin; extend as needed)
   - `NAME`, `PROMPT`, `EPISODE_TIME_S`, objects, stages, level names.
   - `scene()`, `sample(seed, reset_index)`, `place(world)`, `level(model, data)`, a `Recorder` for per-tick stages.
   - Optional `start_state(reset_index)` (arms) and `use_real_layouts(file)`.
   - Every reset path (single eval, batched eval, RL envs) calls the same hooks.

2. **Reset sampling**
   - Random resets drawn from the real reset ranges (measured from the real layouts).
   - Seeded by (seed, reset index) only, so a batch's composition doesn't change a world's layout.
   - Real resets: reset index i = real episode i of the chosen layout file, objects and arm start included.

3. **Grade**
   - Write down the operator's definition (from their notes or the user) and turn it into geometric thresholds in
     the object's frame.
   - Test it on hand-placed states: success, partial, fail, and the edge cases the operator would call.
   - Success holds once achieved for a hold time, if the operator stops the robot there; freeze or stop the world.

4. **Stages**
   - Picked, removed, placed, toppled, and so on, each with the time it first happened.
   - Stages make the gap diagnosable: a gap at "picked" is a different problem from one at "placed".

5. **Real annotations**
   - One file per real eval set: rollout -> episode mapping, and per-stage labels from the operator's notes, with the
     notes kept.
   - Record the source and date. If the rollout -> episode mapping is assumed, say so.

6. **Tests**
   - Every layout settles; the start state is graded 0; placed states grade as designed; the Recorder's fields are
     complete.
   - The real-layout start state matches the dataset (e.g. lift angle within tolerance per runtime).

## Stop Gates

- The operator's success definition is unknown or contradicts the videos.
- A grade can be satisfied by a physically wrong state (e.g. resting on top, not inserted).
- Reset paths disagree about start state or layout.

## Common Mistakes

- **One reset path updated, the others not.**
- **Grading on the last second only** when the operator stops at the first success.
- **Thresholds tuned on sim rollouts** instead of on the operator's labels.
- **A task-level default start pose taken from one runtime** and applied to every policy.
