---
title: Concrete hardness of matmul PoUW
question: Is low-rank-noise matrix-multiplication PoUW hard at practical sizes, not only asymptotically?
track: proof-of-useful-work
kind: hardware-model
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map, kubu-pouw-ai-treaties, proofs-of-useful-work-matmul]
---

## Context

Komargodski and Weinstein prove a lower bound over finite fields, asymptotically and a factor r below honest work. Kubů lists concrete hardness, handling many challenges at once, and a self-cancelling rotation scheme as open problems.

## Why it matters

The protocol's guarantee is only as strong as the hardness of the work at the sizes actually used.

## Progress would look like

A concrete bound, or an attack, for parameter sizes used in production matmuls.
