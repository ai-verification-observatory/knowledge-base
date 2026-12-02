---
title: Proof of useful work
question: Can a prover show that its accelerators are occupied by declared work, useful or not, in a way specialised hardware cannot fake cheaply?
status: open
area: collect
maturity: research
related: [memory-exhaustion, chip-capability-bounds, emergency-shutdown, zk-proofs]
tags: [resource-exhaustion]
---

## Why it matters

Remote evidence that compute is busy would allow emergency shutdown without inspectors, and inference verification with no verifier hardware on site. Progress is mostly mathematics, which is cheap to fund and quick to deploy.

## Approaches

No project in the organisation yet. External: Pearl Research and its polymath problem list. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Komargodski–Weinstein: finite-field matmul PoUW with an asymptotic bound under an unproven conjecture. Pearl: FP8 PoUW on NVIDIA hardware under an informal assumption, about 4 to 5% overhead by its own report. Both give only a lower bound on work, so both need a trusted capacity bound (Kubů, 2026).

## Open questions

- [Concrete hardness of matmul PoUW](../problems/pouw-concrete-hardness.md): Is low-rank-noise matrix-multiplication PoUW hard at practical sizes, not only asymptotically? (hardware-model, high priority)
- [Floating-point PoUW soundness](../problems/pouw-floating-point-soundness.md): Can floating-point PoUW be given a formal hardness assumption and a soundness proof? (math, high priority)
- [ASIC-resistant useless work](../problems/asic-resistant-useless-work.md): Can work for a verifiable shutdown be designed so specialised hardware cannot do it much cheaper than GPUs? (hardware-model, medium priority)
- [PoUW beyond square matmul](../problems/pouw-other-workloads.md): Can PoUW cover attention-shaped and memory-bound work? (hardware-model, medium priority)
- [PoUW overhead](../problems/pouw-overhead.md): What does PoUW cost on production inference and training? (empirical, medium priority)
- [Composing PoUW with ZK proofs](../problems/pouw-zk-composition.md): How do PoUW tickets compose with a zero-knowledge proof that the work belonged to a compliant computation? (math, medium priority)

## Sources

- [Ball, Rosen, Sabin, Vasudevan, Proofs of Useful Work (2017)](../sources/ball-proofs-of-useful-work.md)
- [Basu, The Usefulness Gap in Proof-of-Useful-Work: An Empirical Study of Pearl's cuPOW Protocol (2026)](../sources/basu-pouw-usefulness-gap.md)
- [Badash, Boneh, Komargodski, Srivastava, Hawkeye: Reproducing GPU-Level Non-Determinism (2026)](../sources/hawkeye-gpu-nondeterminism.md)
- [Kubů, Proof of useful work for verifying AI treaties (2026)](../sources/kubu-pouw-ai-treaties.md)
- [Pearl Research, Pearl Floating Point Scheme Specification (2026)](../sources/pearl-floating-point-pouw.md)
- [Pearl Research, Pearl Polymath Project (2026)](../sources/pearl-polymath.md)
- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Komargodski, Weinstein, Proofs of Useful Work from Arbitrary Matrix Multiplication (2025)](../sources/proofs-of-useful-work-matmul.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
