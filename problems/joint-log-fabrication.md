---
title: Jointly consistent fake logs
question: How hard is it to fabricate software logs, attestations and power records that stay consistent while an undeclared workload runs?
track: prover-attestations
kind: empirical
status: open
priority: high
sources: [petrie-compute-verification-priorities]
---

## Context

Each log from prover hardware can be faked. The hypothesis is that a coherent fake across many sources gets harder with each source added. The Petrie draft proposes red-team competitions to test it, cheap because they need no new hardware.

## Why it matters

Transparent auditing of flexible compute use rests on this hypothesis.

## Progress would look like

A competition result: how much covert work red teams ran while passing a blue team's cross-checks, for a stated set of log sources.
