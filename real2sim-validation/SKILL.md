---
name: real2sim-validation
description: Use when comparing a digital twin's policy results with the real cell's - success per policy, MMRV and Pearson r with a bootstrap, per-episode agreement on real layouts, stage-by-stage rates - and writing a verdict on whether the twin can stand in for real evals.
---

# Real-to-Sim Validation

## Overview

A twin is useful for evaluation if it ranks policies as the real cell does, and ideally agrees per episode. Report
both, with uncertainty, and say what the numbers can't show (e.g. two of three policies near zero make a perfect
rank weak evidence).

## When to Use

- Sim evals of 2+ policies with real counterparts on the same layouts.
- After any change to the twin that could move results.

## Agent Algorithm

1. **Collect**
   - Per policy: real successes and episodes, sim runs (seeds) on that policy's own real layouts.
   - Operator annotations per episode.

2. **Rates**
   - Real vs sim success with Wilson intervals; per-seed spread.
   - Stage rates (picked, removed, placed...) real vs sim, to see where any gap opens.

3. **Ranking**
   - MMRV (0 = every pair ordered as real) and Pearson r over policies.
   - Bootstrap over episodes (real outcomes resampled as binomials, sim episodes resampled): medians, 90% intervals,
     and per pair how often the sim keeps the real order.

4. **Per episode**
   - Each real episode's sim success rate over seeds.
   - Compare the rate when real succeeded vs when it failed; AUC; majority-vote agreement against the best constant.

5. **Read it honestly**
   - Constant offsets don't hurt MMRV or r; say so, and report the offset.
   - A policy near 0% in the sim makes its pairs uninformative: flag it and start `sim-gap-diagnosis`.
   - Fewer than 3 policies: ranking metrics are anecdotal.

6. **Write up**
   - A table per policy, the ranking block, per-episode agreement, stage gaps, caveats, and a verdict:
     `trustworthy_for_ranking` | `trustworthy_with_offset` | `not_yet` (name the blocking gap).
   - Publish or share only with the user's OK.

## Report Block

```markdown
| Policy | Real | Sim (seeds) | Real picked | Sim picked |
MMRV <m> (90% <lo>-<hi>), Pearson r <r> (90% <lo>-<hi>), pairs kept: A>B 99%, ...
Per episode: sim | real ok <a>, sim | real fail <b>, AUC <c>
Caveats: ...
Verdict: ...
```

## Stop Gates

- Sim runs used different layouts, start states or rooms from the real set.
- A policy didn't pass its action check.
- Unstable episodes are included.

## Common Mistakes

- **Reporting a perfect MMRV** when one policy collapsed in the sim.
- **Pooling runs across twin versions.** One comparison, one twin version (record the commit).
- **Comparing against old real sets from another room.**
- **Leaving out the per-episode view:** ranking can hold while episodes don't agree.
