---
title: Auditor robustness
question: Can an AI auditor's verdict be trusted when the prover chose the evidence to mislead it?
track: agent-auditing
kind: empirical
status: open
priority: low
sources: [petrie-compute-verification-priorities]
---

## Context

The prover supplies the evidence and can tailor it to the auditor. An LLM auditor is open to prompt injection and selective disclosure.

## Why it matters

An auditor that a prover can steer adds no assurance.

## Progress would look like

A red-team evaluation of an auditor on doctored evidence.
