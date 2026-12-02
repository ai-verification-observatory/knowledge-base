---
title: Robust workload fingerprints
question: Can workloads be classified from telemetry or physical signals so that cheap spoofing fails and no prover data leaks?
track: workload-telemetry
kind: empirical
status: open
priority: medium
sources: [petrie-compute-verification-priorities, gpu-timing-memory-telemetry, hidden-training-telemetry]
---

## Context

Timing probes and telemetry can tell training from inference on cooperative workloads. The Petrie draft calls adversarial robustness and confidentiality the two hard parts: patterns may be cheap to spoof, and the prover must trust the sensor sends nothing else.

## Why it matters

A robust classifier would detect prohibited workloads without proofs or recomputation.

## Progress would look like

A classifier evaluated against a red team that shapes its workload to mimic an allowed one.
