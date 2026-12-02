---
title: Prover attestations
question: Can logs and attestations from the prover's own hardware be trusted, alone or jointly?
status: open
area: collect
maturity: research
related: [workload-telemetry, trustworthy-prover-hardware, flexible-usage-auditing]
tags: []
---

## Why it matters

Prover logs are the cheapest and most detailed evidence: software logs, confidential computing, TPMs, component firmware. A nation-state prover can forge any single one through flaws, leaked keys or backdoors.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Hypothesis, untested: a fake that stays consistent across many log types and physical measurements gets harder with each source. Red-team competitions could test it cheaply. The tech map records open critical failures for TEE attestation.

## Open questions

- [Jointly consistent fake logs](../problems/joint-log-fabrication.md): How hard is it to fabricate software logs, attestations and power records that stay consistent while an undeclared workload runs? (empirical, high priority)
- [Trust in vendor attestations](../problems/attestation-trust-arguments.md): Is there a security argument for trusting attestations from current NVIDIA or Huawei components against a nation-state prover? (hardware, medium priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
