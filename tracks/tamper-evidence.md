---
title: Tamper evidence
question: Can tampering with verifier hardware in a prover's facility be detected?
status: open
area: defend
maturity: research
related: [supply-chain-security, side-channels, network-certifier]
tags: []
---

## Why it matters

Every protocol with verifier devices on site relies on them not being modified. Detecting tampering in a monitored facility is easier than preventing it, so the draft recommends tamper evidence first.

## Approaches

No project yet. Red teaming fits the [redteam](redteam.md) track. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Tools: inspections, tamper-evident packaging, archived camera footage that later algorithms can re-analyse, intelligence. Retrofittable enclosures are unproven. Network encryptors and military FPGAs already resist tampering and could be adapted.

## Open questions

- [Retrofittable tamper-evident enclosures](../problems/retrofittable-enclosures.md): Can a tamper-evident enclosure around one device, fitted in a commercial data centre, survive serious red teaming? (hardware, high priority)
- [Repurposed secure devices](../problems/repurposed-secure-devices.md): How well do the tamper protections of network encryptors and military FPGAs hold under red teaming? (empirical, medium priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
