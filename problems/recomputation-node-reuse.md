---
title: Recomputation node reuse
question: How often can a recomputation node be reused before its accumulated state lets it cheat?
track: recomputation
kind: hardware-model
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

A reused node can store earlier inputs and combine them. Options: use each node rarely, as rarely as once, keep accumulated state to about 1 MB a day, and randomise which node is challenged.

## Why it matters

Node reuse sets the cost of the protocol.

## Progress would look like

A bound on cheating advantage as a function of accumulated state.
