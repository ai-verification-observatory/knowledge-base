---
title: Recomputation
question: What does it prove when a declared computation, rerun on isolated or verifier hardware, reproduces a recorded output?
status: open
area: analyse
maturity: engineering
related: [network-certifier, inference-verification, sampling-soundness]
tags: []
---

## Why it matters

Isolated prover recomputation lets the verifier check outputs without ever seeing weights or transcripts. Sampled recomputation by the verifier is already in commercial use.

## Approaches

No project yet. External: TOPLOC, Verde and others in the tech map. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Recomputation shows an output can be produced from committed weights and a small fresh input, a shape unlike pre-training. Its security level is unclear. Exactness depends on GPU nondeterminism, which bit-exact models and batch-invariant kernels reduce.

## Open questions

- [Nondeterminism tolerance](../problems/nondeterminism-tolerance.md): How much divergence must a recomputation check tolerate on real GPUs, and how much covert information fits in it? (empirical, high priority)
- [What recomputation proves](../problems/recomputation-implies-inference.md): Does passing recomputation with small accumulated state provably rule out training-shaped workloads? (hardware-model, medium priority)
- [Recomputation node reuse](../problems/recomputation-node-reuse.md): How often can a recomputation node be reused before its accumulated state lets it cheat? (hardware-model, medium priority)

## Sources

- [Badash, Boneh, Komargodski, Srivastava, Hawkeye: Reproducing GPU-Level Non-Determinism (2026)](../sources/hawkeye-gpu-nondeterminism.md)
- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
