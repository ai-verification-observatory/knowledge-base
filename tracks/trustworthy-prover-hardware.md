---
title: Trustworthy prover hardware
question: Can compute be designed so that a sceptical verifier trusts what it attests?
status: open
area: collect
maturity: speculative
related: [prover-attestations, supply-chain-security, hardware-roadmap]
tags: []
---

## Why it matters

Hardware built for verification could observe every memory access, far more than external devices. Specialised chips (inference-only, weight-baked, low network bandwidth) could be sold without undermining an agreement.

## Approaches

No project yet. External: Betrusted shows auditable hardware at consumer scale. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Chip changes take five or more years to reach the field. The Petrie draft ranks this below retrofittable and crypto-only approaches but worth some attention.

## Open questions

- [Backdoor-free hardware](../problems/backdoor-free-hardware.md): How can a sceptical state convince itself that a chip has no backdoor planted by another state? (hardware, low priority)
- [Specialised chip limits](../problems/specialised-chip-limits.md): Which hardware limits keep a chip commercially useful but useless for prohibited workloads, and for how long? (hardware, low priority)

## Sources

- [betrusted.io, Betrusted project (ongoing)](../sources/betrusted.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
