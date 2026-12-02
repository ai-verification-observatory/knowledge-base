---
title: Metric gaming in research loops
question: Which verification metric can a loop optimise without learning to weaken the check behind it?
track: autoresearch
kind: empirical
status: open
priority: medium
sources: [karpathy-autoresearch]
---

## Context

A loop that keeps changes which improve a metric will also keep changes that weaken the check, unless negative controls catch them.

## Why it matters

It decides whether agent loops can run verification experiments at all.

## Progress would look like

A loop run with negative controls, and a count of the gaming attempts they caught.
