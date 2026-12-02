---
title: Disabled chip regions
question: Can a verifier confirm that cores and regions disabled on a shipped chip cannot be re-enabled?
track: chip-capability-bounds
kind: hardware
status: open
priority: medium
sources: [petrie-compute-verification-priorities]
---

## Context

Chips ship with regions disabled for defects or to sell one design as several products. Whether fused-off units can be revived determines the real circuit count.

## Why it matters

A chip with hidden enabled cores breaks every capacity bound built on its declared specification.

## Progress would look like

A test, destructive or not, that shows a disabled region stays unusable on a given chip family.
