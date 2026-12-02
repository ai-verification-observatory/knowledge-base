---
title: Clock and power measurement
question: Can tamper-resistant external sensors measure clock frequency or power closely enough to tighten a chip's capacity bound?
track: analog-sensors
kind: hardware
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

Chip audits can express maximum capacity as a function of clock or power. An independent measurement of either narrows the bound. Sensors also give physical signals to cross-check prover logs.

## Why it matters

The main gap in proof-of-work protocols is the capacity bound; sensors are one way to close it.

## Progress would look like

A sensor prototype that measures one accelerator's clock or power under load, with accuracy and a tamper analysis.
