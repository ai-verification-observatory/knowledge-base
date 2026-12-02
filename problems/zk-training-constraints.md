---
title: ZK proofs of training constraints
question: Can a prover show in zero knowledge that a training run stayed within declared FLOP, data and objective limits at frontier scale?
track: training-verification
kind: engineering
status: open
priority: medium
sources: [zk-frontier-training, shavit-chinchilla]
---

## Context

Peigné-Lefebvre et al. argue frontier training verification is feasible. Earlier designs used weight snapshots and spot checks.

## Why it matters

Training claims make up a large part of the claim list.

## Progress would look like

A prototype proof for one constraint on a real training run, with its cost.
