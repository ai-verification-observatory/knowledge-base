---
title: Constrained execution engine
question: Can a fixed, audited engine that accepts only constrained model descriptions run the analysis a verifier needs?
track: isolated-verifier-compute
kind: engineering
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

Verifier compute inside a prover enclosure processes prover-chosen input. Accepting only a constrained graph of transformer blocks with declared dimensions, not arbitrary code, limits the attack surface. Several nodes with different stacks, chosen at random per challenge, raise the bar further.

## Why it matters

This is the fastest general-purpose confidential analysis to build.

## Progress would look like

An engine that runs a frontier open-weight model from such a description, with its input parser fuzzed.
