---
title: Peak capacity bound
question: How can a verifier bound a chip's true peak throughput tightly enough that certified work covers 90 to 98% of it?
track: chip-capability-bounds
kind: hardware
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map, kubu-pouw-ai-treaties]
---

## Context

Throughput is circuit count times operations per cycle times clock frequency. Circuit counts can come from sampled teardowns. Clock frequency has no absolute bound by inspection, because a prover can overclock. Kubů (2026) argues certified work must cover about 90% of true capacity, and 98% or more for the largest provers.

## Why it matters

Proof of useful work and every other resource-exhaustion argument give only a lower bound on work done. Without an upper bound on capacity, the gap is room for covert workloads.

## Progress would look like

A teardown and measurement method that bounds peak FLOP/s and memory bandwidth for one current accelerator, with the bound's assumptions and spread stated.
