---
title: Nondeterminism tolerance
question: How much divergence must a recomputation check tolerate on real GPUs, and how much covert information fits in it?
track: recomputation
kind: empirical
status: partial
priority: high
sources: [hawkeye-gpu-nondeterminism, trustbutveri-tech-map]
---

## Context

GPU results vary with batch, kernel and hardware. Bit-exact models (Hawkeye) and batch-invariant kernels shrink the gap on NVIDIA hardware. Tolerance-based checks such as TOPLOC accept small divergence instead.

## Why it matters

Any tolerance is a channel. Its width bounds how much a prover can hide in outputs.

## Progress would look like

Measured divergence per setting and a bound on the bits a prover can hide in it.
