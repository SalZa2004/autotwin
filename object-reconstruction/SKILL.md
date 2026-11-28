---
name: object-reconstruction
description: Use when reconstructing task objects for a digital twin from CAD, STL, STEP or photos - visual meshes, collision geometry that seats and slides like the real part, mass, friction and appearance.
---

# Object Reconstruction

## Overview

Task objects decide the outcome, and their collision geometry decides whether a correct motion can succeed. A visual
mesh that looks right says nothing about collision: check collision geometry by probing it, not by looking at it.

## When to Use

- New task objects.
- Objects jam, never seat, float, sink, or pass through each other.
- The real part has features (slots, teeth, pockets, play in a box) that matter to the task.

## Agent Algorithm

1. **Get the geometry**
   - Prefer the user's CAD (STEP -> STL with the right units) over scans or estimates.
   - Leave out parts the real object doesn't have in the task (e.g. horns removed) and confirm with the user.
   - Measure from photos only what CAD can't give, and record the uncertainty.

2. **Visual mesh**
   - Decimate for rendering speed, keeping silhouette edges.
   - Colours and materials from photos of the real part (black PLA, white card, metal).

3. **Collision geometry**
   - **Functional features get exact primitives:** teeth, slots, pockets and tongues as exact prisms or box slabs,
     never convex hulls that bridge gaps.
   - Convex decomposition (e.g. CoACD) only for parts whose concavities don't matter. Then verify it with a
     **point-occupancy scan**: sample points in the gaps that must stay open and assert no hull contains them.
   - For mating parts, shrink one side slightly (a few tenths of a mm) so a correct insertion can seat.
   - Fill closed regions with an even-odd (XOR) rule, so a pocket isn't filled by a union.

4. **Mass, inertia, friction**
   - Mass from the datasheet or the volume times density; inertia from the collision geometry.
   - Friction: start from material pairs; tune only against a real outcome you can measure (sliding, toppling), and
     record that it is an estimate.

5. **Initial placement**
   - Objects rest on the support's top surface (table + mat thickness), not at the table height.
   - Settle before t = 0, with no collision on spawn. If the reset sampler can produce overlapping objects, move them
     apart before t = 0, as an operator would, and log it.

6. **Verify**
   - Drop and settle tests: the object comes to rest where the real one stands.
   - Seat tests: a part placed in its target pose stays and grades as success.
   - Slide and topple tests, where the real videos show them.
   - Render next to real photos at matching views.

## Quick Reference

| Problem | Likely cause |
|---|---|
| Part never seats | Hulls bridging tooth or slot gaps; too-tight fit |
| Part floats or sinks a few mm | Placed at the table, not the mat top; overlapping spawn |
| Settle explodes | Interpenetration at spawn; mass or inertia far off |
| Topples too easily | Base too narrow or rounded in collision; friction too low |

## Stop Gates

- The CAD's units or scale are unknown.
- The user's description of the assembled state is ambiguous: render it and ask.
- Collision geometry can't be verified with an occupancy scan.

## Common Mistakes

- **Trusting a convex decomposition visually.**
- **Building the mechanism on an interpretation the user hasn't confirmed.**
- **Tuning friction to make a policy succeed,** rather than to match a measured real behaviour.
- **Forgetting play:** an object in a box or slot can sit anywhere within its clearance. Measure where it sat if it
  matters, and check that the measurement is good to that precision before using it.
