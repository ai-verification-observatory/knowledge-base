---
title: Inference verification without on-site hardware
question: Can inference be verified with no verifier hardware in the data centre, using memory challenges, PoUW and ZK proofs?
track: inference-verification
kind: hardware-model
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

The prover commits to its work by emitting hashes; the verifier challenges a random selection; the prover shows the work was done, unique by nonce and device ID, and part of a compliant computation. Open questions come from the parts: compression, PoUW assumptions, ZK maturity.

## Why it matters

No hardware on site removes tamper and side-channel defences from the problem.

## Progress would look like

An end-to-end design with each component's assumption named and a prototype of the commit-challenge loop.
