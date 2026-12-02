---
title: Trust in vendor attestations
question: Is there a security argument for trusting attestations from current NVIDIA or Huawei components against a nation-state prover?
track: prover-attestations
kind: hardware
status: open
priority: medium
sources: [petrie-compute-verification-priorities, trustbutveri-tech-map]
---

## Context

Confidential computing, TPM and firmware attestations exist today. They fail against provers who exploit flaws, leak manufacturing keys or plant backdoors. The tech map lists open critical failures for TEE remote attestation.

## Why it matters

Trusted prover logs would be the cheapest and most detailed evidence available.

## Progress would look like

A component-by-component threat analysis for one accelerator, stating which attestations survive which attacker.
