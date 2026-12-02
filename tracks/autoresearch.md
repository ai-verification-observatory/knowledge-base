---
title: Autoresearch
question: Can coding agents run AI verification experiments in a loop and produce findings that hold up under human review?
status: open
area: methods
maturity: research
related: [redteam]
tags: []
---

## Why it matters

Every team in the organisation is short of time. If an agent can run the routine part of an experiment (try a change, measure it, keep or revert, write it down) and humans only review, each track moves faster and negative results get recorded instead of forgotten.

## Approaches

| Project | Approach | Status |
|---|---|---|
| [autoresearch](../projects/autoresearch.md) | A research loop against one project and one metric, after Karpathy's autoresearch, and a workflow loop that proposes changes to the organisation's own rules | scaffold |

## What we know

No findings yet.

## Open questions

- [Metric gaming in research loops](../problems/loop-metric-gaming.md): Which verification metric can a loop optimise without learning to weaken the check behind it? (empirical, medium priority)
- [Review cost of loop output](../problems/loop-review-cost.md): How much human review does one loop's output need, and does it beat doing the runs by hand? (empirical, low priority)
- [Workflow loop drift](../problems/workflow-loop-drift.md): Can a workflow loop improve rules, templates and workflows from review friction without drifting from what teams want? (empirical, low priority)

## Sources

- [Karpathy, autoresearch](../sources/karpathy-autoresearch.md)
