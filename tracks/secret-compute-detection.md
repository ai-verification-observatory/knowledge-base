---
title: Secret compute detection
question: How can a verifier find compute a party has not declared?
status: open
area: quantify
maturity: engineering
related: [manufacturing-evidence, physical-inspection]
tags: []
---

## Why it matters

Every protocol that shows declared compute is busy with permitted work is defeated by compute that was never declared. Detection is much easier during construction or right after sale than later.

## Approaches

No project yet. External: location verification specifications and export-control proposals, see Sources. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Methods exist and are partly used by governments: imagery, power anomalies, supply-chain tracking, signals intelligence. Location attestation for chips is specified (sovereignty certificates) but rests on key uniqueness.

## Open questions

- [Chip location attestation](../problems/chip-location-attestation.md): Can timed location attestation bound where a chip is when the prover made the chip and could have copied its key? (hardware, medium priority)
- [Chip registry](../problems/chip-registry.md): What must a registry of chip sales record, and how are its entries checked from sale to decommissioning? (policy, medium priority)
- [Detecting undeclared data centres](../problems/datacentre-detection.md): How reliably can undeclared data centres be found from imagery, power, supply chains and personnel, during construction and after? (empirical, medium priority)

## Sources

- [Avellar, Grunewald, Near-Term Verification Methods for AI Chip Exports (IAPS, 2026)](../sources/iaps-chip-export-verification.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Shavit, What does it take to catch a Chinchilla? (2023)](../sources/shavit-chinchilla.md)
- [Sovereignty Certificates Working Group, Sovereignty Certificate Specification (2026)](../sources/sovereignty-certificates.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
