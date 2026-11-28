---
name: twin-scoping
description: Use at the start of a digital-twin project (or when resuming one with no written contract) to pin down the user's hard rules, the data inventory, frames and units, the acceptance metric and the scope before building anything.
---

# Twin Scoping

## Overview

A twin is judged against the real cell, so before modelling anything write down three things:

- what the real cell is;
- what data describes it;
- what "matches" means.

Most expensive mistakes in twin projects come from an unwritten rule or a misread frame, not from physics.

## When to Use

- New twin project.
- Resuming a project whose rules live only in chat history.
- The user changes a rule (record the amendment with its date).

## Agent Algorithm

1. **Record the user's rules verbatim**
   - Copy them into `docs/TASK_SPEC.md` (or the repo's equivalent), quoted and dated, with amendments appended, never
     edited in place.
   - Typical rules:
     - task objects move only through solver contact;
     - no parameter changes, external forces, welds, state resets or collision exclusions after t = 0;
     - controller feedforward allowed only where the real controller has it;
     - bounds on any offline-planned commands.
   - Split the knobs into **tunable before t = 0** (geometry, mass, friction, initial poses, camera/scene calibration)
     and **fixed after t = 0**.

2. **Resolve ambiguous physical descriptions with the user**
   - Mechanisms described in words ("the jaws closed", "teeth touching") are easy to misread.
   - Render your interpretation and show it before building on it.
   - Record the clarification chain and the accepted reading.

3. **Inventory the data**
   - Real episodes: dataset IDs, cameras with resolution and codec, fps, state/action layout, date and room.
   - Robot description: vendor URDF/MJCF and its version.
   - Object CAD, STL and photos; controller configs (gains, gravity compensation, force limits).
   - Operator outcome notes per episode.
   - Note which runtime recorded each dataset: different runtimes log different frames and reset differently.

4. **Pin down frames and units per dataset**
   - Per runtime, check whether the state is in radians, degrees or a normalized range, and what the gripper's 0..1 or
     0..100 means.
   - Check the joint order and the arm order.
   - Check against data, not docs: the folded rest pose should map onto the joint hard stop in every frame you claim.
   - Write a `to_frame` / `from_frame` pair and test it on each dataset's t = 0 state.

5. **Choose the acceptance metric with the user**
   - Policy ranking: MMRV and Pearson r over 3+ policies with real success rates, with a bootstrap.
   - Per-episode agreement on the real layouts (AUC of sim success rate vs real outcome).
   - Per-stage rates (picked, removed, placed...).
   - Visual match on held-out frames.
   - Agree the policies, the real eval sets and the grading rule up front.

6. **Agree scope**
   - Which episodes and tasks come first, and how many seeds.
   - "Five representative episodes done well" beats "all fifty done badly"; take the user's number.

7. **Write the contract** (rules, inventory, frames, metric, scope) and confirm it with the user.

## Contract Template

```markdown
# Twin contract - <cell> (<date>)
## Rules (verbatim, dated)
## Tunable before t = 0 / fixed after t = 0
## Data inventory (dataset, runtime, room/date, cameras, fps, frame of state/action, outcome labels)
## Frames and units (per runtime; tested conversion functions)
## Acceptance (metric, policies, real sets, grading)
## Scope (episodes, tasks, seeds)
```

## Stop Gates

- A rule is ambiguous or contradicts the data.
- A dataset's state frame can't be identified from its own values.
- No real outcome labels exist for the acceptance metric.

## Common Mistakes

- **Assuming logged joints are degrees** (or radians) without checking the rest pose.
- **Assuming all runtimes start the robot in the same pose.** Measure the t = 0 state per dataset.
- **Assuming one room for all datasets.** Mats, tables and lighting change between recording periods; date every dataset.
- **Paraphrasing the user's rules.** Paraphrases drift; quote them.
- **Building a whole pipeline on an unconfirmed reading** of a mechanism.
