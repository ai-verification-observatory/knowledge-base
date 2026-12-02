---
title: Evaluated model equals deployed model
question: How does a verifier bind the model that was evaluated to the model that is deployed?
track: evaluation-verification
kind: engineering
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

Weight commitments, recomputation and certifier records can tie served outputs to committed weights. The same commitment must cover the evaluation.

## Why it matters

Evaluation results mean nothing if a different model serves users.

## Progress would look like

An end-to-end demonstration from an evaluation to served outputs under one commitment.
