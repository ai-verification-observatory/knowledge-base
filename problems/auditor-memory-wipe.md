---
title: Auditor memory wipe
question: Can an AI auditor inspect confidential evidence and leave only a verdict, with no other information leaving?
track: agent-auditing
kind: empirical
status: open
priority: low
sources: [petrie-compute-verification-priorities]
---

## Context

An AI agent auditor inside confidential infrastructure, or inside a zero-knowledge proof, could check broad policies and then have its memory wiped. The verdict is itself a channel.

## Why it matters

It would cover claims no workload-specific protocol covers.

## Progress would look like

A design that bounds the bits leaving per audit, and a test of that bound.
