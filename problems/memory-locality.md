---
title: Memory locality
question: Can timed challenges tell memory next to the cores from host or remote memory, and with what margin?
track: memory-exhaustion
kind: hardware
status: open
priority: medium
sources: [sash-memory-exhaustion-note, miri-low-trust-compute-verification]
---

## Context

Challenged state must sit in HBM next to the compute cores. Timing distinguishes local from remote memory only if the latency gap exceeds the jitter.

## Why it matters

Without locality, a prover answers challenges from cheap remote memory and keeps HBM for covert work.

## Progress would look like

Measured response-time distributions for HBM, host memory and a remote device on one accelerator.
