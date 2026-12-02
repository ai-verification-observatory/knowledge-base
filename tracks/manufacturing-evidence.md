---
title: Manufacturing evidence
question: Can records of chip manufacturing be collected now in a form another state will find credible later?
status: open
area: quantify
maturity: engineering
related: [secret-compute-detection, chip-capability-bounds]
tags: []
---

## Why it matters

Negative claims need an upper bound on how much compute a party holds. The supply chain has chokepoints (lithography tools, specialised materials) where production can be counted. Records made now are much harder to dispute than records reconstructed later.

## Approaches

No project yet. The tech map lists chip registries and manufacturing records as proposed, with no implementation. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Argued, not tested: hash commitments can fix a log now and reveal it later; witnesses raise credibility. Candidate records are tool usage, technician hours, chokepoint materials and stored scrap (Petrie, 2026).

## Open questions

- [Credible manufacturing logs](../problems/credible-manufacturing-logs.md): Which records of chip manufacturing can be committed now so that another state will accept them years later? (engineering, high priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
