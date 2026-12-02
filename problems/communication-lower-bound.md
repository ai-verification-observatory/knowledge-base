---
title: Communication lower bound for training
question: What is the least inter-node communication frontier training needs, given low-communication methods?
track: covert-training
kind: math
status: open
priority: high
sources: [petrie-agenda-math-map, diloco]
---

## Context

The inference-only protocol assumes pre-training needs TB/s between nodes. DiLoCo-type methods cut communication sharply. The maths note asks for a communication-complexity lower bound for distributed optimisation; the draft does not raise the issue.

## Why it matters

If training fits in kB/s, the inference protocol's bandwidth argument fails.

## Progress would look like

A lower bound under a stated model, or a training run that beats the bandwidth the protocol assumes.
