---
title: Certifier formal verification
question: Can the network certifier's data path be formally verified to pass only certified data, including timing and header channels?
track: network-certifier
kind: math
status: open
priority: high
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map]
---

## Context

The certifier logic is small and does not branch on packet content, so it suits formal verification. The maths note lists it as logic and formal methods that depend on software only.

## Why it matters

The inference verification protocol rests on the certifier blocking everything it does not record.

## Progress would look like

A machine-checked proof of information isolation and certification for a certifier implementation, with its hardware assumptions listed.
