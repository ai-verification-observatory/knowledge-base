---
title: Side channels
question: How much information can leave or enter through channels other than the monitored network, and can it be detected or blocked?
status: open
area: defend
maturity: research
related: [network-certifier, isolated-verifier-compute, analog-sensors]
tags: [physical-side-channels]
---

## Why it matters

Certifiers and isolated analysis assume physical isolation. Power, electromagnetic and acoustic emissions, hidden radios and physical transport break it.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Tolerance depends on the scenario: large covert training needs channels across thousands of devices for weeks, while one low-bandwidth leak can break confidentiality. SCIFs protect a few nodes; production compute needs cheaper shielding or inspection.

## Open questions

- [Tolerable covert bandwidth](../problems/tolerable-covert-bandwidth.md): How much unmonitored bandwidth can each protocol tolerate, and can covert channels at that rate be detected? (hardware-model, high priority)
- [Deniable emitters](../problems/deniable-emitters.md): How can a verifier tell a deliberate side channel from ordinary emissions of standard components? (hardware, medium priority)
- [Retrofit shielding](../problems/retrofit-shielding.md): Can shielding around existing racks block out-of-band channels at a cost short of a SCIF? (engineering, medium priority)

## Sources

- [Nevo et al., Securing AI Model Weights (RAND, 2024)](../sources/nevo-securing-weights.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
