---
title: Binding the proved reply to the served one
question: How does a protocol show that the reply it proves is the reply actually served?
track: proof-of-inference
kind: engineering
status: open
priority: medium
sources: []
---

## Context

A proof binds a reply to committed weights. It does not show the proved reply was served, who owns the weights, or that the model is safe. A network certifier on the serving path is one way to bind the two.

## Why it matters

Without the binding, a prover proves honest replies and serves others.

## Progress would look like

A protocol that ties certifier records to proofs, with an end-to-end test.
