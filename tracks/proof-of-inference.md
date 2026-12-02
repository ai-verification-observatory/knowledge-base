---
title: Proof of inference
question: What does it cost to prove that a reply is exactly what a committed model computes for a prompt, and what does each proof actually establish?
status: open
area: analyse
maturity: research
related: [zk-proofs, recomputation, overhead-benchmarks, inference-verification]
tags: []
---

## Why it matters

Every reply from an AI service arrives on trust. A proof of inference lets anyone check, on an ordinary CPU and without the weights, that the reply came from the committed model. Several open provers now exist, but each reports on its own model, precision, hardware and clock boundaries, so their numbers cannot be read side by side.

## Approaches

| Project | Approach | Status |
|---|---|---|
| [inference-proofs](../projects/inference-proofs.md) | Open benchmark: fixed workload, pinned commits, six correctness gates before any cost is shown, public claim cards | active |

## What we know

No findings recorded here yet. Results live at [inferenceproofs.ai](https://www.inferenceproofs.ai), each with its model, hardware and claim card.

## Open questions

- [Adversarial soundness testing](../problems/adversarial-soundness-testing.md): Who tests the soundness and weight-secrecy claims of proof systems adversarially? (empirical, medium priority)
- [Comparing trust models](../problems/cross-trust-model-comparison.md): How can proofs, sampling, recomputation and trusted hardware be compared on one scale? (empirical, medium priority)
- [Binding the proved reply to the served one](../problems/served-reply-binding.md): How does a protocol show that the reply it proves is the reply actually served? (engineering, medium priority)

## Sources

- [Inference Proofs RFCs](https://github.com/ai-verification-observatory/inference-proofs/blob/main/rfcs/README.md)
- [Attestable, Proving LLMs at Scale (2026)](../sources/attestable-proving-llms-scale.md)
- [Sun, Li, Zhang, zkLLM: Zero Knowledge Proofs for Large Language Models (CCS 2024)](../sources/zkllm.md)
