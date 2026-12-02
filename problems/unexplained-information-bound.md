---
title: Bound on unexplained information
question: How many covert bits can hide in the gap between an approximate model and the actual output?
track: sampling-soundness
kind: math
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map, trustbutveri-tech-map]
---

## Context

The inference protocol narrows bandwidth from TB/s to GB/s by isolation, to MB/s by the certifier, and to kB/s or less by recomputation. The last step rests on quantifying covert bits in the approximation gap. The maths note asks for a rigorous capacity bound.

## Why it matters

This number is what the inference verification protocol promises.

## Progress would look like

A capacity bound under a stated model of the approximation, checked against an attack that tries to reach it.
