---
title: Verifier-keyed signatures
question: Can resource-exhaustion protocols leave telemetry signatures keyed by values the verifier chooses?
track: workload-telemetry
kind: hardware-model
status: open
priority: low
sources: []
---

## Context

Raised in community discussion: co-design challenge work so its physical or telemetry signature depends on a verifier key, making authorised work recognisable and hard to imitate.

## Why it matters

It would combine the remote evidence of proof of work with cheap telemetry checks.

## Progress would look like

A construction and an argument that a prover without the key cannot produce the expected signature.
