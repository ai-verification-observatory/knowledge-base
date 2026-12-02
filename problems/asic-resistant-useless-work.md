---
title: ASIC-resistant useless work
question: Can work for a verifiable shutdown be designed so specialised hardware cannot do it much cheaper than GPUs?
track: proof-of-useful-work
kind: hardware-model
status: open
priority: medium
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

Proof of useless work could show compute is busy, and so not running anything else, without inspectors. Hashes fail because ASICs compute them far faster. Work that needs HBM bandwidth and matmul may not. This is an optimality argument relative to a hardware model.

## Why it matters

It would let emergency shutdown be checked remotely.

## Progress would look like

A work function with a lower bound on its cost on any hardware, relative to a GPU, under a stated cost model.
