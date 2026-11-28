# AutoTwin

Build a digital twin of a real robot cell: a simulator that reproduces the cell closely enough that policies rank,
succeed and fail in it as they do on the real robot. An AI agent does the work, phase by phase, from the
user's CAD, photos and recorded episodes.

The skills come from building a MuJoCo twin of a bimanual arm cell (several manipulation tasks, three policy families).
Most of what is here is what went wrong first.

## Quick Start

Clone this repo alongside the twin's repo (or keep it in the monorepo), then tell your agent:

```text
Read ../autotwin/README.md. Assess the twin's current phase, confirm with me, then follow the matching skill.
```

## Phase Router

Inspect the twin repo and report your best guess; wait for confirmation before continuing.

| Signal | Phase |
|--------|-------|
| No contract, no data inventory, the user's rules only in chat | 0 - `twin-scoping` |
| No robot model, or arm poses from logged states look wrong | 1 - `robot-model-assembly` |
| Task objects missing, or they jam / pass through / sit wrong | 1 - `object-reconstruction` |
| Sim camera views don't overlay the real frames | 2 - `camera-calibration` |
| Room, mats, table or per-episode start layouts not measured | 2 - `scene-layout-reconstruction` |
| The sim arm doesn't follow logged commands like the real one | 2 - `controller-sysid` |
| Objects tunnel, explode, never seat, or grasps slip | 2 - `contact-physics` |
| No task module (reset, grade, stages) or grades disagree with the operator's | 3 - `task-definition` |
| Logged real commands have not been replayed in the sim yet | 4 - `open-loop-replay` |
| Policies have not been run closed loop in the sim | 5 - `policy-in-the-loop` |
| Sim results exist but nobody has compared them with real | 6 - `real2sim-validation` |
| Sim and real disagree and the cause is unknown | 7 - `sim-gap-diagnosis` |

Phases 1-2 interleave: a camera fit needs the robot model, a layout fit needs the camera, a contact fit needs the
objects. Each skill names what it depends on.

## Skill Map

- `twin-scoping/SKILL.md` - the contract: the user's hard rules, data inventory, frames and units, acceptance metrics, scope.
- `robot-model-assembly/SKILL.md` - the robot: vendor model, base placement, joint zeros, state frames, gripper map, start poses.
- `object-reconstruction/SKILL.md` - task objects from CAD/STL/photos: visual and collision geometry, mass, friction, look.
- `camera-calibration/SKILL.md` - fixed and wrist cameras: pose, mount, field of view, latency, colour, the render pipeline.
- `scene-layout-reconstruction/SKILL.md` - room geometry per period, and each real episode's t = 0 layout and arm state.
- `controller-sysid/SKILL.md` - the real controller replicated: gains, gravity compensation, delay, payloads, springs.
- `contact-physics/SKILL.md` - solver settings, collision fidelity, grasp physics, stability, GPU/CPU parity.
- `task-definition/SKILL.md` - a task module: objects, reset sampling, real-layout resets, per-tick grade, stages.
- `open-loop-replay/SKILL.md` - logged real commands replayed against the reconstructed scene; outcome agreement.
- `policy-in-the-loop/SKILL.md` - real checkpoints run through the cell's runtime interface; the policy action check.
- `real2sim-validation/SKILL.md` - MMRV, Pearson r, bootstrap, per-episode agreement, stage numbers, verdicts.
- `sim-gap-diagnosis/SKILL.md` - bisecting a sim-to-real gap one factor at a time.
- `cell-profiles/` - how to write a per-cell profile (where its numbers, scripts and caveats live). Private cells keep theirs in their own repo.

## Agent Contract

- **This repo is a reference.** Apply it to the twin's repo; don't copy AutoTwin files into it.
- **Read the skill's Agent Algorithm first.** In-repo skills are canonical over memory or similarly named global skills.
- **The user's rules about the sim are hard constraints.** Typical ones: no object moved except through solver
  contact, no parameters changed after t = 0. Record them verbatim (`twin-scoping`) and check every proposed fix
  against them. A fix that edits object state mid-rollout is never allowed, however tempting.
- **Evidence or it didn't happen.**
  - Every "the sim matches" claim comes with a real-vs-sim image (overlay, side by side or blend) or a held-out number.
  - Fit on some episodes; report on others.
- **Change one thing per experiment, and record null results.** "Tried X, no effect" is a result; write it down
  next to the number.
- **Every calibrated number lives in one config,** with how it was fitted and on what data, in a calibration doc.
  Superseded values are marked superseded, not deleted.
- **Ask first:**
  - before cluster jobs (the tests must pass first);
  - before large downloads (say the size);
  - before publishing anything.
- **Never push the user's datasets, and never publish private model or dataset names.**
- **Commits:** keep messages short, in the repo's style, and commit only when the user asks.

## Adding A Cell

Follow `cell-profiles/README.md`. Give the robot, cameras, runtimes, datasets, where the twin's configs and scripts
live, and its caveats. Never store secrets. A private cell's profile stays in a private repo.
