---
title: Hidden memory capacity
question: Can a verifier show that ECC bits and overprovisioned regions in HBM, RAM and SSDs hold no covert data?
track: chip-capability-bounds
kind: hardware
status: open
priority: medium
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

Memory devices hold more physical cells than their usable capacity: ECC bits and spare regions that swap in for faulty ones. The Petrie draft asks memory makers to make ECC auditable and to disable spare regions provably, for example by blowing fuses.

## Why it matters

Memory-state challenges assume the verifier knows how much fast memory a device has. Hidden capacity lets a prover hold covert state beside the challenged state.

## Progress would look like

A bound on usable hidden capacity for one HBM generation, or a method that works on chips already deployed.
