---
title: Emergency shutdown
question: Can a verifier confirm at short notice that all declared compute is off and stays off?
status: open
area: protocols
maturity: deployable
related: [physical-inspection, proof-of-useful-work, secret-compute-detection]
tags: []
---

## Why it matters

A shutdown in response to an AI emergency, such as a loss of control or approaching dangerous recursive self-improvement, is only credible if both sides can check it. The draft wants it ready to deploy immediately.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Today: declared locations and inspectors at known sites. With R&D: full compute accounting and proof of useless work, which shows compute is busy without inspection but removes 'silence' as evidence.

## Open questions

- [Reliability of external signals](../problems/remote-signal-reliability.md): When do external signals such as cooling towers and power lines reliably show that compute inside is off? (empirical, high priority)
- [Emergency shutdown specification](../problems/shutdown-protocol-spec.md): What would a deployable emergency shutdown protocol specify, from declarations to proof that compute stays off? (engineering, high priority)
- [Shutdown exercise design](../problems/shutdown-exercise-design.md): How should a red-team exercise that keeps compute running during a simulated shutdown be set up and scored? (empirical, medium priority)

## Sources

- [Clymer, Can governments quickly and cheaply slow AI training? (2026)](../sources/clymer-slow-ai-training.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
