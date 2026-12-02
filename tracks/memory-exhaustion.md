---
title: Memory exhaustion
question: Can a verifier tell that an accelerator's memory is fully occupied by a declared workload, leaving none for an undeclared one?
status: open
area: collect
maturity: research
related: [proof-of-useful-work, chip-capability-bounds, inference-verification]
tags: [resource-exhaustion]
---

## Why it matters

If a verifier knows a device's memory size and can check that declared state fills it, it has a bound on what else can run there. That is one building block for checking how compute is used, for example that a cluster serves declared inference and not undeclared training.

## Approaches

| Project | Approach | Status |
|---|---|---|
| [poc-memory-exhaustion](../projects/poc-memory-exhaustion.md) | To be defined by the maintainer: claim, setting, adversary, mechanism | scaffold |

Other approaches to the same question are welcome as separate projects.

## What we know

No findings yet.

## Open questions

- [Challenge function design](../problems/challenge-function-design.md): What challenge function needs GPU memory bandwidth and matmul so only a GPU can answer in time? (hardware-model, high priority)
- [Compression of challenged state](../problems/state-compression.md): Can weights or KV cache be compressed so a prover decompresses them inside the challenge window and frees memory? (hardware-model, high priority)
- [Memory locality](../problems/memory-locality.md): Can timed challenges tell memory next to the cores from host or remote memory, and with what margin? (hardware, medium priority)
- [Layering resource challenges](../problems/resource-layering.md): Can memory, compute and bandwidth challenges run side by side on one device? (hardware-model, medium priority)
- [Response deadline](../problems/response-deadline.md): Can the honest response time be short enough to block cheating while network latency and kernel launch fit inside it? (engineering, medium priority)

## Sources

- [Monfared, Ganji, Holcomb, Tajik, Timing and Memory Telemetry on GPUs for AI Governance (2026)](../sources/gpu-timing-memory-telemetry.md)
- [Kubů, Proof of useful work for verifying AI treaties (2026)](../sources/kubu-pouw-ai-treaties.md)
- [Cankaya, A system overview for near-term, low-trust AI compute verification (MIRI, 2026)](../sources/miri-low-trust-compute-verification.md)
- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Dziembowski, Faust, Kolmogorov, Pietrzak, Proofs of Space (CRYPTO 2015)](../sources/proofs-of-space.md)
- [Komargodski, Weinstein, Proofs of Useful Work from Arbitrary Matrix Multiplication (2025)](../sources/proofs-of-useful-work-matmul.md)
- [SASH, Exploring Memory Exhaustion as a Verification Approach (2026)](../sources/sash-memory-exhaustion-note.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
