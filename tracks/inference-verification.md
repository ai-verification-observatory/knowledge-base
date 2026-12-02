---
title: Inference verification
question: Can a verifier confirm that compute serves inference of a declared model and nothing else?
status: open
area: protocols
maturity: engineering
related: [network-certifier, recomputation, zk-proofs, sampling-soundness, covert-training, memory-exhaustion]
tags: [inference-verification, mandatory-global-prompts]
---

## Why it matters

Allowing inference while restricting training keeps most of compute's commercial value, so pacing agreements cost less. It is easier than verifying arbitrary workloads, and it yields tools for other protocols.

## Approaches

No project yet. External: MIRI's system overview and AI 2040's inference-only stack. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: The best-understood protocol: a certifier on every inference node, prover-encrypted traffic, and random challenges answered by isolated recomputation or ZK proofs. Bandwidth narrows from TB/s to GB/s by isolation, MB/s by the certifier and kB/s by challenges. It needs hardware on site, is exposed to side channels and verifies a rigid claim.

## Open questions

- [Production certifier test](../problems/production-certifier-test.md): Can a frontier open-weight model be served at high utilisation on a multi-GPU node behind a network certifier? (engineering, high priority)
- [Inference verification without on-site hardware](../problems/no-onsite-hardware-inference.md): Can inference be verified with no verifier hardware in the data centre, using memory challenges, PoUW and ZK proofs? (hardware-model, medium priority)
- [Mandatory global prompts](../problems/mandatory-global-prompts.md): Can a verifier confirm that every instance of a known model runs with a mandatory prompt or safeguard? (engineering, low priority)

## Sources

- [Kokotajlo et al. (AI Futures Project), AI 2040: Plan A (2026)](../sources/ai-2040-plan-a.md)
- [Cankaya, A system overview for near-term, low-trust AI compute verification (MIRI, 2026)](../sources/miri-low-trust-compute-verification.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
