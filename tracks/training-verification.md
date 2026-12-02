---
title: Training verification
question: Can a prover show that a training run stayed within declared limits on compute, data and objective?
status: open
area: protocols
maturity: research
related: [zk-proofs, weight-smuggling, covert-training]
tags: []
---

## Why it matters

Training claims make up much of the claim menu: run size, data, RL objective. Each workload type with a protocol makes declared-workload agreements less restrictive.

## Approaches

No project yet. [Start one](../workflows/start-a-project.md).

## What we know

No findings yet. State of the art from sources, not reproduced here: Proof of learning was broken by spoofing attacks. Recent work argues ZK verification of frontier training is feasible. Testing whether a model saw given data is empirical ML.

## Open questions

- [Training data exposure](../problems/training-data-exposure.md): Can a verifier test whether a model was trained on particular data? (empirical, medium priority)
- [ZK proofs of training constraints](../problems/zk-training-constraints.md): Can a prover show in zero knowledge that a training run stayed within declared FLOP, data and objective limits at frontier scale? (engineering, medium priority)
- [Proof-of-learning soundness](../problems/proof-of-learning-soundness.md): Can training-transcript verification resist the spoofing that broke proof of learning? (math, low priority)

## Sources

- [Petrie, Research Priorities for AI Compute Verification (draft, 2026)](../sources/petrie-compute-verification-priorities.md)
- [Fang et al., Proof-of-Learning is Currently More Broken Than You Think (2022)](../sources/proof-of-learning-broken.md)
- [Jia et al., Proof-of-Learning: Definitions and Practice (IEEE S&P 2021)](../sources/proof-of-learning.md)
- [Shavit, What does it take to catch a Chinchilla? (2023)](../sources/shavit-chinchilla.md)
- [Strategic Stability Alliance, AI Verification Tech Map (2026)](../sources/trustbutveri-tech-map.md)
- [Peigné-Lefebvre, Nguyen, Wang, Zero knowledge verification for frontier AI training is possible (2026)](../sources/zk-frontier-training.md)
