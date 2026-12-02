---
title: Utilisation headroom
question: How can a verifier be confident that a prover cannot reach higher utilisation than the utilisation it demonstrates?
track: chip-capability-bounds
kind: hardware-model
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

Power, cooling, scheduling and error correction keep real utilisation below peak. LLM inference uses matmul units at roughly 40 to 90% of theoretical peak. A prover can claim its declared workload saturates the hardware while keeping headroom.

## Why it matters

Capacity arguments compare demonstrated work with achievable work, not theoretical peak. A loose estimate of achievable utilisation leaves covert capacity.

## Progress would look like

A model of achievable utilisation per workload shape, checked against the best published kernels, with a margin a verifier can defend.
