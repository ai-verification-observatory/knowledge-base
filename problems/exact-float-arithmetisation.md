---
title: Exact low-precision arithmetisation
question: Can circuits emulate low-precision hardware arithmetic exactly, including rounding, scaling and accumulation?
track: zk-proofs
kind: math
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

Current proofs use integer approximations, and the approximation error shows up as unexplained information. Exact emulation of formats such as NVFP4, or production inference in integer arithmetic, with batch-invariant kernels, could explain nearly all of an honest output.

## Why it matters

Unexplained information is where covert data hides.

## Progress would look like

A circuit for one low-precision matmul that matches hardware bit for bit, with its cost.
