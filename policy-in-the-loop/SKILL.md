---
name: policy-in-the-loop
description: Use when running real policy checkpoints closed loop in a digital twin - through the same runtime interface, preprocessing and chunking as the real cell - including checkpoint loading across library versions, the policy action check, batched cluster evals and run provenance.
---

# Policy in the Loop

## Overview

The sim must run the same model, with the same inputs and the same action handling, as the real cell. Prove the
model is the real one before reading anything into its sim success: replay real observations through the sim's
policy wrapper and compare with the actions the real robot recorded.

## When to Use

- A new checkpoint or policy family.
- A new library version, or a checkpoint trained with an older one.
- A policy that fails in the sim for no visible reason.

## Agent Algorithm

1. **Match the runtime**
   - Robot interface: observation keys, camera names, state frame, gripper units.
   - Preprocessing: the checkpoint's own saved processors and normalization assets, never reconstructed from memory.
   - Chunking: chunk length, steps executed, control rate (the eval rate, not a module default), latency.
   - The prompt string exactly as on the real cell.

2. **Load the checkpoint faithfully**
   - When a library version renamed or merged config fields, translate them in a versioned compat step, with the
     old values mapped to their exact new meaning. Fail loudly on a combination the new version can't express.
   - **Never drop unknown fields:** a new default (e.g. a fine-tuning mode) can silently build a different model.
   - No monkey patching, and never edit files in an installed package (shared caches spread the edit).

3. **Policy action check** (before any eval)
   - Take a real eval dataset of this checkpoint and feed its recorded observations through the sim's wrapper.
   - Compare the predicted actions with the recorded ones at a few time offsets:
     - **match:** the right offset;
     - **spread:** a resample of the same input;
     - **mismatch:** a different episode.
   - Pass when match is about the size of spread and far below mismatch.

4. **Eval runs**
   - Real layouts and start states for comparisons; several seeds (4+); 50 episodes per seed.
   - Record per run: code commit, container, checkpoint revision, scene overrides as applied, layout file, seeds, the
     camera LUT and other appearance options.
   - Settings a policy needs for batching (e.g. CUDA graphs off) go into run overrides, recorded the same way.

5. **Cluster hygiene**
   - Tests pass before submitting, and the user approves jobs.
   - Short time limits help backfill.
   - Exclude nodes that stalled before.
   - Build every JSON argument with tools the login node has, and echo it before submitting.

6. **Log the eval**
   - Provenance, metrics, stages, qualitative notes from rendered rollouts, and a verdict.
   - Then hand off to `real2sim-validation`.

## Stop Gates

- The policy action check fails or wasn't run.
- The checkpoint loads only after dropping fields.
- Run metadata is missing the applied scene or layout file.

## Common Mistakes

- **Reading a 0% sim result** before checking that the model loads as trained.
- **A different control rate or chunk execution** from the real cell.
- **Starting every policy from one runtime's start pose.**
- **An empty scene override accepted silently** (a failed command substitution): the run then has no calibration
  overrides at all.
