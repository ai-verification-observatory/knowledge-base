---
title: Flexible usage auditing
question: Can an auditor allow flexible use of compute while detecting prohibited workloads?
status: open
area: protocols
maturity: research
related: [prover-attestations, agent-auditing, workload-telemetry]
tags: []
---

## Why it matters

The least restrictive verification case: everything allowed except named workloads, such as very large training runs or specific RL methods.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Near term: transparent auditor access to software, hardware logs and staff, which relies on logs being jointly hard to fake and costs the prover confidentiality. A red-team competition could measure how much covert work audits catch. AVERI's auditing work is a possible base.

## Open questions

- [Covert work competition](../problems/covert-work-competition.md): Does a red-team versus blue-team competition give a useful measure of how much covert work an auditor catches? (empirical, medium priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
