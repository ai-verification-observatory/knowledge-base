---
title: Workload telemetry
question: Can telemetry from or around a chip tell authorised from unauthorised workloads, including against a prover who shapes it?
status: open
area: collect
maturity: research
related: [analog-sensors, prover-attestations, proof-of-useful-work]
tags: [telemetry]
---

## Why it matters

A classifier that tells training from inference from counters, timing or physical signals would detect prohibited work without proofs.

## Approaches

No project yet. External: GPU timing and memory probes, telemetry-based training detection. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Research demonstrations classify cooperative workloads from GPU timing and telemetry. Robustness to spoofing and confidentiality for the prover are open.

## Open questions

- [Robust workload fingerprints](../problems/robust-workload-fingerprints.md): Can workloads be classified from telemetry or physical signals so that cheap spoofing fails and no prover data leaks? (empirical, medium priority)
- [Verifier-keyed signatures](../problems/verifier-keyed-signatures.md): Can resource-exhaustion protocols leave telemetry signatures keyed by values the verifier chooses? (hardware-model, low priority)

## Sources

- [Monfared, Ganji, Holcomb, Tajik, Timing and Memory Telemetry on GPUs for AI Governance (2026)](../sources/gpu-timing-memory-telemetry.md)
- [Rahman, Tajdari, Detecting Hidden ML Training With Zero-Overhead Telemetry (2026)](../sources/hidden-training-telemetry.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
