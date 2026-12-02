---
title: Analog sensors
question: What can external sensors on power, heat, clock and emissions tell a verifier about prover compute?
status: open
area: collect
maturity: engineering
related: [chip-capability-bounds, workload-telemetry, side-channels]
tags: []
---

## Why it matters

Sensors give physical evidence the prover does not control. Four uses: measuring power or clock to tighten capacity bounds, cross-checking logs, fingerprinting workloads, and detecting covert side channels.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Clock and power measurement pairs with chip audits and proof of work. Fingerprint classification looks hard to make both robust and confidential.

## Open questions

- [Clock and power measurement](../problems/clock-power-measurement.md): Can tamper-resistant external sensors measure clock frequency or power closely enough to tighten a chip's capacity bound? (hardware, medium priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
