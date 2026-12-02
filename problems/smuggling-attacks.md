---
title: Weight smuggling attacks
question: How can weights or training state move between runs to defeat a per-run compute cap, and at what bandwidth?
track: weight-smuggling
kind: empirical
status: open
priority: medium
sources: []
---

## Context

Raised in community discussion, with attacks, mitigations and prototypes as separate threads. A cap per training run fails if one run continues another's training.

## Why it matters

Training caps are among the simplest training rules to state.

## Progress would look like

A prototype that combines two capped runs, with the bandwidth it used.
