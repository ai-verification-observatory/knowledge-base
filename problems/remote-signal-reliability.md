---
title: Reliability of external signals
question: When do external signals such as cooling towers and power lines reliably show that compute inside is off?
track: emergency-shutdown
kind: empirical
status: open
priority: high
sources: [petrie-compute-verification-priorities]
---

## Context

Inspectors inside a site could check whether liquid cooling can be diverted from the towers and whether outdoor power lines carry all the load. Remote checks miss hidden cooling paths and cannot confirm chips are still inside.

## Why it matters

Reliable external signals would make shutdown cheap to monitor after one inspection.

## Progress would look like

A checklist that, once inspected, makes a site's external signals trustworthy, tested against a red team.
