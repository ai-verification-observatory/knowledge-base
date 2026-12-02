---
title: Isolated verifier compute
question: Can verifier compute inside a prover-controlled enclosure analyse confidential evidence and release only a checkable result?
status: open
area: analyse
maturity: engineering
related: [recomputation, side-channels, tamper-evidence, agent-auditing]
tags: []
---

## Why it matters

It is the fastest general-purpose confidential analysis to build. The prover can recompute the expected certificate to check that it hides nothing.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Each side's assurance rests on a physical assumption: the enclosure contains the verifier's hardware, and the prover cannot extract the verifier's key.

## Open questions

- [Constrained execution engine](../problems/constrained-execution-engine.md): Can a fixed, audited engine that accepts only constrained model descriptions run the analysis a verifier needs? (engineering, medium priority)
- [Enclosure key extraction](../problems/enclosure-key-extraction.md): Can the verifier's signing key in a prover-held enclosure resist physical extraction? (hardware, medium priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
