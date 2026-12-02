---
title: Claim graph analysis
question: Can a tool check automatically that a proof's claim graph represents inference and nothing else?
track: zk-proofs
kind: math
status: open
priority: medium
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

A ZK proof of inference is a graph of sub-claims. The verifier needs assurance that the graph computes the declared model, not some other computation dressed as inference.

## Why it matters

It is the step from 'a proof verified' to 'this was inference'.

## Progress would look like

A checker that accepts honest inference graphs and rejects a suite of disguised ones.
