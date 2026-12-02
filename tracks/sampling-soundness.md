---
title: Sampling soundness
question: What guarantee does a sampled, bit-exact check give against a prover hiding information in its outputs?
status: open
area: analyse
maturity: research
related: [zk-proofs, recomputation, inference-verification]
tags: [sampling-soundness, hybrid-protocol, formal-proofs-for-bounds]
---

## Why it matters

Sampling makes verification affordable: within a proof, across outputs, and across time. The inference protocol's promise, kB/s or less of covert bandwidth, rests on how much information survives a sampled check.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Argued, not proved: sparse sub-sampling of vector products catches meaningful tampering up to 100,000 times cheaper than a full proof. The maths note ranks a proof of this among the highest-priority problems.

## Open questions

- [Soundness of sub-sampled proofs](../problems/subsampling-soundness.md): How much covert capacity survives when a random fraction of vector products inside a proof is checked bit-exactly? (math, high priority)
- [Bound on unexplained information](../problems/unexplained-information-bound.md): How many covert bits can hide in the gap between an approximate model and the actual output? (math, high priority)
- [Formal error bounds](../problems/approximation-error-bounds.md): Can formal proofs bound the error between bit-exact and approximate computation? (math, medium priority)
- [Hybrid sampled protocol](../problems/hybrid-protocol.md): Can a sampled bit-exact component combine with a weaker full-coverage component into one protocol with a stated guarantee? (math, medium priority)
- [Audit sampling against a strategic prover](../problems/strategic-audit-sampling.md): What sampling strategy is optimal against a prover who chooses when and where to cheat? (math, medium priority)

## Sources

- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
