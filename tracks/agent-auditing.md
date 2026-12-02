---
title: Agent auditing
question: Can AI agents audit confidential evidence inside isolated infrastructure and release only a verdict?
status: open
area: analyse
maturity: speculative
related: [isolated-verifier-compute, flexible-usage-auditing, zk-proofs]
tags: [agent-auditing]
---

## Why it matters

An auditor agent could check broad policies that no workload-specific protocol covers, then have its memory wiped. It is the general, speculative route to verifying flexible compute use.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: No demonstration recorded here.

## Open questions

- [Auditor memory wipe](../problems/auditor-memory-wipe.md): Can an AI auditor inspect confidential evidence and leave only a verdict, with no other information leaving? (empirical, low priority)
- [Auditor robustness](../problems/auditor-robustness.md): Can an AI auditor's verdict be trusted when the prover chose the evidence to mislead it? (empirical, low priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
