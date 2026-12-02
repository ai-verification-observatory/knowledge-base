---
title: Backdoor-free hardware
question: How can a sceptical state convince itself that a chip has no backdoor planted by another state?
track: trustworthy-prover-hardware
kind: hardware
status: open
priority: low
sources: [petrie-compute-verification-priorities, betrusted]
---

## Context

Approaches: hardware designed from the start for sceptical audit, non-destructive inspection of silicon, uniform FPGA fabric with unpredictable logic placement so backdoors cannot target specific gates, and redundancy across supply chains.

## Why it matters

Trusted prover hardware could observe every memory read and write, far more than external devices can.

## Progress would look like

A design and an audit method that a red team with fabrication access fails to backdoor undetected.
