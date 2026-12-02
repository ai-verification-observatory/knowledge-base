---
title: Enclosure key extraction
question: Can the verifier's signing key in a prover-held enclosure resist physical extraction?
track: isolated-verifier-compute
kind: hardware
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

The verifier trusts results only if the prover cannot extract the signing key from hardware in its own enclosure.

## Why it matters

A stolen key lets the prover sign any result.

## Progress would look like

A red-team result against a candidate enclosure and key store.
