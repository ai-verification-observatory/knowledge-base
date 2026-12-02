---
title: Supply chain security
question: Can verifier devices be trusted despite backdoors or key extraction during manufacture?
status: open
area: defend
maturity: research
related: [tamper-evidence, trustworthy-prover-hardware]
tags: []
---

## Why it matters

A backdoored device or an extracted key lets a prover forge attestations.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Known defences: simple homogeneous components that are easier to scan, redundant devices from different suppliers, and attestations without secret keys that inspectors read out physically.

## Open questions

- [Keyless attestation](../problems/keyless-attestation.md): Can verifier devices avoid secret keys, for example by writing attestations to local memory that inspectors read out? (engineering, medium priority)
- [Multi-source redundancy](../problems/multi-source-redundancy.md): How much assurance does chaining verifier devices from different supply chains add? (hardware-model, medium priority)

## Sources

- [betrusted.io, Betrusted project (ongoing)](../sources/betrusted.md)
- [Nevo et al., Securing AI Model Weights (RAND, 2024)](../sources/nevo-securing-weights.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
