---
title: Network certifier
question: Can a device certify all traffic leaving a node and block everything it does not certify, at the bandwidth workloads need?
status: open
area: collect
maturity: engineering
related: [inference-verification, recomputation, side-channels, tamper-evidence]
tags: [network-taps]
---

## Why it matters

The certifier is required for inference verification with recomputation and is a building block for other protocols. The prover encrypts traffic, so the verifier can build the device. Placed on inference outputs, it also keeps a log of agent actions that the prover's own software cannot alter, for incident postmortems.

## Approaches

No project yet. External: SASH confidential network logger and others listed in the tech map. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: The logic is small and fits an FPGA. 1 Gb/s suffices for inference; training needs 400 to 1600 Gb/s. Repurposed network encryptors or military FPGAs are a candidate route. Out-of-band channels and nation-state physical attacks remain.

## Open questions

- [Certifier formal verification](../problems/certifier-formal-verification.md): Can the network certifier's data path be formally verified to pass only certified data, including timing and header channels? (math, high priority)
- [High-bandwidth certifier](../problems/high-bandwidth-certifier.md): Can a certifier run at 800 Gb/s with the security of a 1 Gb/s design? (engineering, high priority)
- [Certifier production](../problems/certifier-production.md): Who can manufacture production certifiers, and can a domestic black-box recorder deployment come first? (engineering, medium priority)

## Sources

- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
