---
title: Weight smuggling
question: Can weights or training state be moved between runs to defeat a per-run compute cap, and how is that stopped?
status: open
area: protocols
maturity: research
related: [training-verification, covert-training]
tags: [smuggling-attacks, smuggling-mitigations, smuggling-prototypes, weight-locking]
---

## Why it matters

A cap per training run is simple to state. It fails if one run picks up where another stopped.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Attacks, mitigations and prototypes are discussed as separate community threads. Weight locking is a candidate mitigation.

## Open questions

- [Weight smuggling attacks](../problems/smuggling-attacks.md): How can weights or training state move between runs to defeat a per-run compute cap, and at what bandwidth? (empirical, medium priority)
- [Weight smuggling mitigations](../problems/smuggling-mitigations.md): Which mechanisms stop one training run continuing another's training? (hardware-model, medium priority)

## Sources

None yet.
