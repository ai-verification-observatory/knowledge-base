---
title: Formal verification of ZK verifiers
question: Can the ZKP verifier code and the uniqueness and causality of its claim list be formally verified?
track: zk-proofs
kind: math
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

Security review should cover the verifier codebase and check that each claim is unique and causally ordered. Lean is a candidate. ZK trust rests on mathematics, which makes machine-checked correctness possible.

## Why it matters

A bug in the verifier voids the proof's guarantee.

## Progress would look like

A machine-checked verifier for one proof system used in AI inference.
