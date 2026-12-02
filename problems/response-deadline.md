---
title: Response deadline
question: Can the honest response time be short enough to block cheating while network latency and kernel launch fit inside it?
track: memory-exhaustion
kind: engineering
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

The deadline must be shorter than any cheating strategy and longer than honest latency, including kernel launches. The challenger should be within a few kilometres over a direct link.

## Why it matters

A loose deadline lets a prover fetch or decompress state.

## Progress would look like

Measured honest response times and the margin to the fastest known cheat.
