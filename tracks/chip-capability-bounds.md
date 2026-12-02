---
title: Chip capability bounds
question: Can a verifier bound a chip's maximum throughput, memory and bandwidth from teardowns and measurement?
status: open
area: quantify
maturity: research
related: [proof-of-useful-work, memory-exhaustion, analog-sensors]
tags: []
---

## Why it matters

Capacity bounds decide which chips an agreement covers and make resource-exhaustion arguments work. Proof of work gives a lower bound on work done; the gap to the true upper bound is room for covert work.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Throughput is circuit count times operations per cycle times clock. Counts can come from sampled teardowns; clock frequency and achievable utilisation cannot be bounded by inspection alone. Memory devices hide ECC and spare cells.

## Open questions

- [Peak capacity bound](../problems/peak-capacity-bound.md): How can a verifier bound a chip's true peak throughput tightly enough that certified work covers 90 to 98% of it? (hardware, high priority)
- [Disabled chip regions](../problems/disabled-regions.md): Can a verifier confirm that cores and regions disabled on a shipped chip cannot be re-enabled? (hardware, medium priority)
- [Hidden memory capacity](../problems/hidden-memory-capacity.md): Can a verifier show that ECC bits and overprovisioned regions in HBM, RAM and SSDs hold no covert data? (hardware, medium priority)
- [Utilisation headroom](../problems/utilisation-headroom.md): How can a verifier be confident that a prover cannot reach higher utilisation than the utilisation it demonstrates? (hardware-model, medium priority)

## Sources

- [Kubů, Proof of useful work for verifying AI treaties (2026)](../sources/kubu-pouw-ai-treaties.md)
- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
