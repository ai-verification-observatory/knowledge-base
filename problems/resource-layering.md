---
title: Layering resource challenges
question: Can memory, compute and bandwidth challenges run side by side on one device?
track: memory-exhaustion
kind: hardware-model
status: open
priority: medium
sources: [sash-memory-exhaustion-note]
---

## Context

Memory is one of three resources a verifier can try to exhaust, with compute and memory bandwidth. A prover may trade one against another.

## Why it matters

A single exhausted resource leaves the others for covert work.

## Progress would look like

A combined challenge whose bound accounts for trades between resources.
