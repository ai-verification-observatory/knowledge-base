---
title: Proving cost
question: Can proving cost fall far enough that sampled weekly or daily proofs are cheap at frontier scale?
track: zk-proofs
kind: engineering
status: open
priority: high
sources: [petrie-compute-verification-priorities, attestable-proving-llms-scale]
---

## Context

Proofs typically cost around 10^4 times the computation. The Petrie draft estimates one transcript per NVL72-day, so 300 proofs a week takes about 40 NVL72s, around USD 160 million. Attestable reports much faster proofs.

## Why it matters

Cost sets the detection window: 300 proofs a day gives daily instead of weekly confidence.

## Progress would look like

Independently reproduced proving times for a frontier-scale model.
