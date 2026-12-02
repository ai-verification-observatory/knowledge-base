---
title: PoUW beyond square matmul
question: Can PoUW cover attention-shaped and memory-bound work?
track: proof-of-useful-work
kind: hardware-model
status: open
priority: medium
sources: [petrie-compute-verification-priorities, kubu-pouw-ai-treaties]
---

## Context

Attention's matrix shapes do not suit current schemes. The Petrie draft suggests memory-bandwidth PoUW, for example hashing data already loaded into cache.

## Why it matters

Inference is largely memory-bound; matmul-only PoUW leaves much of the hardware unaccounted.

## Progress would look like

A scheme for one attention or memory-bound kernel with its overhead measured.
