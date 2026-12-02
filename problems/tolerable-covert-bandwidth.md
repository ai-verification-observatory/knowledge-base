---
title: Tolerable covert bandwidth
question: How much unmonitored bandwidth can each protocol tolerate, and can covert channels at that rate be detected?
track: side-channels
kind: hardware-model
status: open
priority: high
sources: [petrie-compute-verification-priorities]
---

## Context

Some scenarios need covert channels across thousands of devices for weeks, which is comparatively easy to detect. Others fail with a single low-bandwidth leak, such as algorithmic insight leaving a verifier analysis node.

## Why it matters

Side channels are the shared weakness of every protocol that relies on physical isolation.

## Progress would look like

A per-protocol table of tolerable bandwidth against measured detection thresholds.
