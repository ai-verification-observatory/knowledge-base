---
title: Production zero-knowledge proofs
question: What would make zero-knowledge proofs of AI workloads reliable, adaptable and fast enough to base decisions on?
status: open
area: analyse
maturity: research
related: [proof-of-inference, sampling-soundness, inference-verification, training-verification]
tags: [formal-verification-for-zkp, co-design, beacons]
---

## Why it matters

ZK proofs root trust in mathematics, not hardware, and combined with remote evidence could remove verifier hardware and inspectors entirely. The Petrie draft names production ZK proofs as a top priority that can absorb much funding.

## Approaches

Related: [inference-proofs](../projects/inference-proofs.md) benchmarks existing provers. No project builds proof systems yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Applying ZK proofs to LLMs is at the stage of papers and prototypes. Typical cost is about 10^4 times the computation; Attestable reports faster. Verification needs less than zkML usually assumes: sampling a few hundred outputs a week can be enough.

## Open questions

- [Exact low-precision arithmetisation](../problems/exact-float-arithmetisation.md): Can circuits emulate low-precision hardware arithmetic exactly, including rounding, scaling and accumulation? (math, high priority)
- [Proving cost](../problems/zkp-cost.md): Can proving cost fall far enough that sampled weekly or daily proofs are cheap at frontier scale? (engineering, high priority)
- [Formal verification of ZK verifiers](../problems/zkp-formal-verification.md): Can the ZKP verifier code and the uniqueness and causality of its claim list be formally verified? (math, high priority)
- [Hiding model architecture](../problems/architecture-hiding.md): Can a proof hide the model architecture, for example by recursion? (math, medium priority)
- [Claim graph analysis](../problems/claim-graph-analysis.md): Can a tool check automatically that a proof's claim graph represents inference and nothing else? (math, medium priority)
- [Interactive protocols against grinding](../problems/interactive-beacons.md): Do interactive protocols with verifier randomness prevent the grinding that Fiat–Shamir allows, and at what cost? (math, medium priority)
- [ZK-friendly architectures](../problems/zk-friendly-architectures.md): Can model architectures be co-designed to be cheaper to prove, for training and inference, without losing capability? (empirical, low priority)

## Sources

- [Attestable, Proving LLMs at Scale (2026)](../sources/attestable-proving-llms-scale.md)
- [Kang, Hashimoto, Stoica, Sun, Scaling up Trustless DNN Inference with Zero-Knowledge Proofs (2022)](../sources/kang-zk-dnn-inference.md)
- [Which parts of the Petrie agenda depend only on mathematics (note, 2026)](../sources/petrie-agenda-math-map.md)
- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
- [Peigné-Lefebvre, Nguyen, Wang, Zero knowledge verification for frontier AI training is possible (2026)](../sources/zk-frontier-training.md)
- [Sun, Li, Zhang, zkLLM: Zero Knowledge Proofs for Large Language Models (CCS 2024)](../sources/zkllm.md)
