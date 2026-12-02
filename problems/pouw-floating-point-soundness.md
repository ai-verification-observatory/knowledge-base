---
title: Floating-point PoUW soundness
question: Can floating-point PoUW be given a formal hardness assumption and a soundness proof?
track: proof-of-useful-work
kind: math
status: open
priority: high
sources: [kubu-pouw-ai-treaties, pearl-floating-point-pouw, pearl-polymath]
---

## Context

Pearl's FP8 scheme works on real hardware but rests on an informal assumption, and the soundness of its jackpot policy is open. Kubů classes both as among the most tractable open problems: explicit schemes, provable or numerically testable.

## Why it matters

GPUs compute in floating point; a finite-field scheme does not fit production workloads.

## Progress would look like

A formal statement of the assumption with a reduction, or a counterexample, and a soundness proof for the jackpot policy.
