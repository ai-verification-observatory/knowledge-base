---
title: What recomputation proves
question: Does passing recomputation with small accumulated state provably rule out training-shaped workloads?
track: recomputation
kind: hardware-model
status: open
priority: medium
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

Isolated prover recomputation shows that an output can be rebuilt from committed weights and a small fresh input in limited time. The claim that this rules out training is an information-flow statement the maths note says could be formalised.

## Why it matters

The protocol's conclusion, no covert training, rests on this step.

## Progress would look like

A formal statement and proof under an explicit model of state and time.
