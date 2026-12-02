---
title: Covert training
question: Which training methods could run under a protocol that permits inference or caps training, and what do they need?
status: open
area: protocols
maturity: research
related: [inference-verification, weight-smuggling, training-verification]
tags: [exotic-training, lookup-tables]
---

## Why it matters

Inference-only protocols assume training needs far more bandwidth and fresh state than inference. Methods that break the assumption break the protocol.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: DiLoCo-type training cuts inter-node communication sharply. No lower bound on the communication frontier training needs is known. Lookup-table methods are named in community discussion; their scope is not yet defined.

## Open questions

- [Communication lower bound for training](../problems/communication-lower-bound.md): What is the least inter-node communication frontier training needs, given low-communication methods? (math, high priority)
- [Inference-shaped training](../problems/inference-shaped-training.md): Which training methods look like inference to a verifier, and what bandwidth do they need? (empirical, medium priority)

## Sources

- [Douillard et al., DiLoCo: Distributed Low-Communication Training of Language Models (2023)](../sources/diloco.md)
- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
