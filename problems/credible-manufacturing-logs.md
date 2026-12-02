---
title: Credible manufacturing logs
question: Which records of chip manufacturing can be committed now so that another state will accept them years later?
track: manufacturing-evidence
kind: engineering
status: open
priority: high
sources: [petrie-compute-verification-priorities]
---

## Context

Candidate records: use of semiconductor manufacturing equipment and chips produced per machine, technician headcount and hours, chokepoint materials, and stored scrap. Hash commitments can fix a log's content now without revealing it. External witnesses can raise credibility.

## Why it matters

Negative claims need an upper bound on how much compute exists. Records made after the fact are much easier to fake than records committed while production happens.

## Progress would look like

A pilot that commits one fab's or one tool's production log, with a stated adversary and an argument for why a sceptical state could accept it later.
