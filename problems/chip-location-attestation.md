---
title: Chip location attestation
question: Can timed location attestation bound where a chip is when the prover made the chip and could have copied its key?
track: secret-compute-detection
kind: hardware
status: open
priority: medium
sources: [petrie-compute-verification-priorities, petrie-agenda-math-map, sovereignty-certificates, iaps-chip-export-verification]
---

## Context

A challenger times a signed nonce: a fast reply bounds the signer's distance by c times half the round trip. This holds only if one device holds the key. A prover that manufactured the chip may have copied it. The maths note classes this as a hardware problem, not mathematics.

## Why it matters

Location attestation is how a chip registry stays accurate after sale.

## Progress would look like

A key-provisioning scheme whose uniqueness a sceptical state can check, or a protocol that does not depend on key uniqueness.
