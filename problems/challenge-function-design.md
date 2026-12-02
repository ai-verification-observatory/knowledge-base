---
title: Challenge function design
question: What challenge function needs GPU memory bandwidth and matmul so only a GPU can answer in time?
track: memory-exhaustion
kind: hardware-model
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

The memory-state challenge asks for y = f(x, nonce) over the claimed HBM state x. f should need random-access bandwidth and matmul, use hashes to occupy general compute, and optionally hide x. Memory-hard and bandwidth-hard functions are a known cryptographic area.

## Why it matters

f decides what a fast reply proves.

## Progress would look like

A candidate f with a cost argument relative to a hardware model and a measured honest response time.
