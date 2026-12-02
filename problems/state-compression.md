---
title: Compression of challenged state
question: Can weights or KV cache be compressed so a prover decompresses them inside the challenge window and frees memory?
track: memory-exhaustion
kind: hardware-model
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map, sash-memory-exhaustion-note]
---

## Context

The Petrie draft calls this the main open question for memory-state challenges. Defences: occupy compute so none is left to decompress, or post-train weights to be hard to compress. The maths note calls it the best mathematical entry point beyond PoUW and ZK: a lower bound on decompression time, or provably incompressible weights.

## Why it matters

If state compresses well, memory challenges do not bound what else the device holds.

## Progress would look like

A lower bound on decompression time inside the window for a stated hardware model, or a post-training method with a measured compression floor and quality cost.
