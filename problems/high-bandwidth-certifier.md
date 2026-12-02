---
title: High-bandwidth certifier
question: Can a certifier run at 800 Gb/s with the security of a 1 Gb/s design?
track: network-certifier
kind: engineering
status: open
priority: high
sources: [petrie-compute-verification-priorities]
---

## Context

1 Gb/s is enough for inference verification. General workloads such as training need 400 to 1600 Gb/s. Existing tamper-resistant network encryptors and military FPGAs might be reprogrammed as certifiers, and several in series from different supply chains raise assurance.

## Why it matters

Certifiers are a building block for protocols beyond inference.

## Progress would look like

A certifier prototype at 400 Gb/s or more, with measured throughput and latency, on hardware with a known tamper-resistance record.
