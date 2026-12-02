# Index

Entry point for people and agents. Update it in the same pull request as the note you add.

The map has four layers. [Claims](#claims) are what an agreement might ask to verify. [Tracks](#tracks) are research questions that give evidence for claims. [Problems](problems) are the open questions inside each track. Projects and [findings](#recent-findings) are our work on them.

35 tracks, 87 open problems (22 high priority), 23 claims, 4 projects.

## Tracks

### Quantify compute

How much relevant compute exists, and where.

| Track | Question | Maturity | Problems | Projects |
|---|---|---|---|---|
| [Chip capability bounds](tracks/chip-capability-bounds.md) | Can a verifier bound a chip's maximum throughput, memory and bandwidth from teardowns and measurement? | research | 4 | none |
| [Manufacturing evidence](tracks/manufacturing-evidence.md) | Can records of chip manufacturing be collected now in a form another state will find credible later? | engineering | 1 | none |
| [Secret compute detection](tracks/secret-compute-detection.md) | How can a verifier find compute a party has not declared? | engineering | 3 | none |

### Collect evidence

Measurements of how compute is used.

| Track | Question | Maturity | Problems | Projects |
|---|---|---|---|---|
| [Analog sensors](tracks/analog-sensors.md) | What can external sensors on power, heat, clock and emissions tell a verifier about prover compute? | engineering | 1 | none |
| [Memory exhaustion](tracks/memory-exhaustion.md) | Can a verifier tell that an accelerator's memory is fully occupied by a declared workload, leaving none for an undeclared one? | research | 5 | [poc-memory-exhaustion](projects/poc-memory-exhaustion.md) |
| [Network certifier](tracks/network-certifier.md) | Can a device certify all traffic leaving a node and block everything it does not certify, at the bandwidth workloads need? | engineering | 3 | none |
| [Physical inspection](tracks/physical-inspection.md) | What can inspectors confirm on site about compute presence, power state and network configuration, and how long does it hold? | deployable | 1 | none |
| [Proof of useful work](tracks/proof-of-useful-work.md) | Can a prover show that its accelerators are occupied by declared work, useful or not, in a way specialised hardware cannot fake cheaply? | research | 6 | none |
| [Prover attestations](tracks/prover-attestations.md) | Can logs and attestations from the prover's own hardware be trusted, alone or jointly? | research | 2 | none |
| [Trustworthy prover hardware](tracks/trustworthy-prover-hardware.md) | Can compute be designed so that a sceptical verifier trusts what it attests? | speculative | 2 | none |
| [Workload telemetry](tracks/workload-telemetry.md) | Can telemetry from or around a chip tell authorised from unauthorised workloads, including against a prover who shapes it? | research | 2 | none |

### Analyse evidence

Checking evidence against claims without exposing the prover's secrets.

| Track | Question | Maturity | Problems | Projects |
|---|---|---|---|---|
| [Agent auditing](tracks/agent-auditing.md) | Can AI agents audit confidential evidence inside isolated infrastructure and release only a verdict? | speculative | 2 | none |
| [Isolated verifier compute](tracks/isolated-verifier-compute.md) | Can verifier compute inside a prover-controlled enclosure analyse confidential evidence and release only a checkable result? | engineering | 2 | none |
| [Proof of inference](tracks/proof-of-inference.md) | What does it cost to prove that a reply is exactly what a committed model computes for a prompt, and what does each proof actually establish? | research | 3 | [inference-proofs](projects/inference-proofs.md) |
| [Recomputation](tracks/recomputation.md) | What does it prove when a declared computation, rerun on isolated or verifier hardware, reproduces a recorded output? | engineering | 3 | none |
| [Sampling soundness](tracks/sampling-soundness.md) | What guarantee does a sampled, bit-exact check give against a prover hiding information in its outputs? | research | 5 | none |
| [Production zero-knowledge proofs](tracks/zk-proofs.md) | What would make zero-knowledge proofs of AI workloads reliable, adaptable and fast enough to base decisions on? | research | 7 | none |

### Defend against physical circumvention

Keeping verifier hardware and isolation intact.

| Track | Question | Maturity | Problems | Projects |
|---|---|---|---|---|
| [Side channels](tracks/side-channels.md) | How much information can leave or enter through channels other than the monitored network, and can it be detected or blocked? | research | 3 | none |
| [Supply chain security](tracks/supply-chain-security.md) | Can verifier devices be trusted despite backdoors or key extraction during manufacture? | research | 2 | none |
| [Tamper evidence](tracks/tamper-evidence.md) | Can tampering with verifier hardware in a prover's facility be detected? | research | 2 | none |

### Protocols

Tools combined to verify specific claims, and the attacks they must survive.

| Track | Question | Maturity | Problems | Projects |
|---|---|---|---|---|
| [Covert training](tracks/covert-training.md) | Which training methods could run under a protocol that permits inference or caps training, and what do they need? | research | 2 | none |
| [Emergency shutdown](tracks/emergency-shutdown.md) | Can a verifier confirm at short notice that all declared compute is off and stays off? | deployable | 3 | none |
| [Evaluation verification](tracks/evaluation-verification.md) | Can a verifier confirm that a declared evaluation ran on the deployed model and produced the reported result? | research | 1 | none |
| [Flexible usage auditing](tracks/flexible-usage-auditing.md) | Can an auditor allow flexible use of compute while detecting prohibited workloads? | research | 1 | none |
| [Inference verification](tracks/inference-verification.md) | Can a verifier confirm that compute serves inference of a declared model and nothing else? | engineering | 3 | none |
| [Threat models](tracks/threat-models.md) | Can one abstract threat model let verification mechanisms be compared and composed? | research | 1 | none |
| [Training verification](tracks/training-verification.md) | Can a prover show that a training run stayed within declared limits on compute, data and objective? | research | 3 | none |
| [Weight smuggling](tracks/weight-smuggling.md) | Can weights or training state be moved between runs to defeat a per-run compute cap, and how is that stopped? | research | 2 | none |

### Strategy

Work beyond technical R&D.

| Track | Question | Maturity | Problems | Projects |
|---|---|---|---|---|
| [Agreement design](tracks/agreement-design.md) | Which agreement structures work with the verification that exists, and stay robust to secret compute? | research | 2 | none |
| [Hardware roadmap](tracks/hardware-roadmap.md) | Which chip design changes would break or enable verification designs, and who watches for them? | research | 1 | none |
| [Verification requirements](tracks/verification-requirements.md) | Which properties will agreements need verified, now and later, and how are they defined precisely? | research | 1 | none |
| [Whistleblowing](tracks/whistleblowing.md) | Can people and AI agents inside a prover act as credible whistleblowers and deter violations? | speculative | 1 | none |

### Methods

How the organisation does the research.

| Track | Question | Maturity | Problems | Projects |
|---|---|---|---|---|
| [Autoresearch](tracks/autoresearch.md) | Can coding agents run AI verification experiments in a loop and produce findings that hold up under human review? | research | 3 | [autoresearch](projects/autoresearch.md) |
| [Overhead benchmarks](tracks/overhead-benchmarks.md) | How should the cost a verification mechanism imposes on permitted workloads be measured and compared? | research | 1 | none |
| [Red team](tracks/redteam.md) | Can agents find what breaks a verification design, experiment or prototype before anyone relies on it? | research | 3 | [redteam](projects/redteam.md) |

## High-priority problems

Problems the sources rank as most directly blocking. All problems are in [`problems/`](problems).

| Problem | Track | Kind |
|---|---|---|
| [Peak capacity bound](problems/peak-capacity-bound.md) | [Chip capability bounds](tracks/chip-capability-bounds.md) | hardware |
| [Communication lower bound for training](problems/communication-lower-bound.md) | [Covert training](tracks/covert-training.md) | math |
| [Reliability of external signals](problems/remote-signal-reliability.md) | [Emergency shutdown](tracks/emergency-shutdown.md) | empirical |
| [Emergency shutdown specification](problems/shutdown-protocol-spec.md) | [Emergency shutdown](tracks/emergency-shutdown.md) | engineering |
| [Production certifier test](problems/production-certifier-test.md) | [Inference verification](tracks/inference-verification.md) | engineering |
| [Credible manufacturing logs](problems/credible-manufacturing-logs.md) | [Manufacturing evidence](tracks/manufacturing-evidence.md) | engineering |
| [Challenge function design](problems/challenge-function-design.md) | [Memory exhaustion](tracks/memory-exhaustion.md) | hardware-model |
| [Compression of challenged state](problems/state-compression.md) | [Memory exhaustion](tracks/memory-exhaustion.md) | hardware-model |
| [Certifier formal verification](problems/certifier-formal-verification.md) | [Network certifier](tracks/network-certifier.md) | math |
| [High-bandwidth certifier](problems/high-bandwidth-certifier.md) | [Network certifier](tracks/network-certifier.md) | engineering |
| [Concrete hardness of matmul PoUW](problems/pouw-concrete-hardness.md) | [Proof of useful work](tracks/proof-of-useful-work.md) | hardware-model |
| [Floating-point PoUW soundness](problems/pouw-floating-point-soundness.md) | [Proof of useful work](tracks/proof-of-useful-work.md) | math |
| [Jointly consistent fake logs](problems/joint-log-fabrication.md) | [Prover attestations](tracks/prover-attestations.md) | empirical |
| [Nondeterminism tolerance](problems/nondeterminism-tolerance.md) | [Recomputation](tracks/recomputation.md) | empirical |
| [Soundness of sub-sampled proofs](problems/subsampling-soundness.md) | [Sampling soundness](tracks/sampling-soundness.md) | math |
| [Bound on unexplained information](problems/unexplained-information-bound.md) | [Sampling soundness](tracks/sampling-soundness.md) | math |
| [Tolerable covert bandwidth](problems/tolerable-covert-bandwidth.md) | [Side channels](tracks/side-channels.md) | hardware-model |
| [Retrofittable tamper-evident enclosures](problems/retrofittable-enclosures.md) | [Tamper evidence](tracks/tamper-evidence.md) | hardware |
| [Property definitions](problems/property-definitions.md) | [Verification requirements](tracks/verification-requirements.md) | policy |
| [Exact low-precision arithmetisation](problems/exact-float-arithmetisation.md) | [Production zero-knowledge proofs](tracks/zk-proofs.md) | math |
| [Proving cost](problems/zkp-cost.md) | [Production zero-knowledge proofs](tracks/zk-proofs.md) | engineering |
| [Formal verification of ZK verifiers](problems/zkp-formal-verification.md) | [Production zero-knowledge proofs](tracks/zk-proofs.md) | math |

## Claims

From the menu in the [Petrie draft](sources/petrie-compute-verification-priorities.md). A claim with no track is a gap.

| Claim | Category | Polarity | Tracks |
|---|---|---|---|
| [Chip X can execute at most Y FLOP/s.](claims/chip-peak-throughput.md) | compute | positive | [chip-capability-bounds](tracks/chip-capability-bounds.md), [analog-sensors](tracks/analog-sensors.md) |
| [Declared compute is off and stays off.](claims/compute-shut-down.md) | compute | negative | [emergency-shutdown](tracks/emergency-shutdown.md), [physical-inspection](tracks/physical-inspection.md), [proof-of-useful-work](tracks/proof-of-useful-work.md), [analog-sensors](tracks/analog-sensors.md) |
| [A party holds no more than X units of relevant compute.](claims/compute-stock-bound.md) | compute | negative | [manufacturing-evidence](tracks/manufacturing-evidence.md), [secret-compute-detection](tracks/secret-compute-detection.md), [chip-capability-bounds](tracks/chip-capability-bounds.md) |
| [This data centre holds this many chips of this type, with this network topology, and no other compute.](claims/data-centre-inventory.md) | compute | negative | [physical-inspection](tracks/physical-inspection.md), [secret-compute-detection](tracks/secret-compute-detection.md) |
| [The model was trained on declared data, with no material of specified categories.](claims/declared-training-data.md) | training | positive | [training-verification](tracks/training-verification.md) |
| [No inference here generates data for training elsewhere.](claims/no-inference-for-training-data.md) | training | negative | [inference-verification](tracks/inference-verification.md), [agent-auditing](tracks/agent-auditing.md) |
| [No pre-training runs in this cluster or data centre.](claims/no-pretraining.md) | training | negative | [inference-verification](tracks/inference-verification.md), [network-certifier](tracks/network-certifier.md), [recomputation](tracks/recomputation.md), [covert-training](tracks/covert-training.md) |
| [No training of any kind runs in this cluster or data centre.](claims/no-training.md) | training | negative | [inference-verification](tracks/inference-verification.md), [flexible-usage-auditing](tracks/flexible-usage-auditing.md), [covert-training](tracks/covert-training.md) |
| [These reinforcement learning steps used a declared objective and did not optimise against the chain of thought.](claims/rl-objective.md) | training | positive | [training-verification](tracks/training-verification.md) |
| [A training run stayed within declared limits on total FLOP, bandwidth and memory.](claims/training-run-limits.md) | training | positive | [training-verification](tracks/training-verification.md), [weight-smuggling](tracks/weight-smuggling.md), [proof-of-useful-work](tracks/proof-of-useful-work.md) |
| [The model that was evaluated is the model that is deployed.](claims/evaluated-is-deployed.md) | evaluation | positive | [evaluation-verification](tracks/evaluation-verification.md), [inference-verification](tracks/inference-verification.md), [proof-of-inference](tracks/proof-of-inference.md) |
| [Model X scored Y on evaluation Z.](claims/evaluation-result.md) | evaluation | positive | [evaluation-verification](tracks/evaluation-verification.md) |
| [These chips run inference of known model M and nothing else.](claims/declared-inference-only.md) | inference | negative | [inference-verification](tracks/inference-verification.md), [network-certifier](tracks/network-certifier.md), [recomputation](tracks/recomputation.md), [zk-proofs](tracks/zk-proofs.md), [memory-exhaustion](tracks/memory-exhaustion.md), [proof-of-useful-work](tracks/proof-of-useful-work.md) |
| [Inference runs with specified safeguards: approved system prompts, steering vectors, classifiers.](claims/inference-safeguards.md) | inference | positive | [inference-verification](tracks/inference-verification.md), [proof-of-inference](tracks/proof-of-inference.md) |
| [The deployed model is updated no more often than every X days.](claims/model-update-rate.md) | inference | positive | [inference-verification](tracks/inference-verification.md), [proof-of-inference](tracks/proof-of-inference.md) |
| [No more than Y FLOP of inference serves prohibited tasks.](claims/prohibited-task-inference-cap.md) | inference | negative | [agent-auditing](tracks/agent-auditing.md), [flexible-usage-auditing](tracks/flexible-usage-auditing.md) |
| [No more than Y FLOP of inference runs on undeclared models.](claims/undeclared-model-inference-cap.md) | inference | negative | [inference-verification](tracks/inference-verification.md), [proof-of-inference](tracks/proof-of-inference.md) |
| [No more than X of this compute performs automated AI research.](claims/automated-research-cap.md) | control | negative | [agent-auditing](tracks/agent-auditing.md) |
| [The model's chain of thought is legible to humans, and traces are kept for X days.](claims/legible-chain-of-thought.md) | control | positive | **gap** |
| [Model weights have not left this data centre without approval through a defined process.](claims/weights-stay.md) | control | negative | [network-certifier](tracks/network-certifier.md), [side-channels](tracks/side-channels.md), [tamper-evidence](tracks/tamper-evidence.md) |
| [A tamper-evident log of major decisions exists, such as approving a weight transfer or switching a sub-cluster to training.](claims/decision-audit-log.md) | governance | positive | **gap** |
| [Major decisions about this compute are made by specified parties.](claims/decision-authority.md) | governance | positive | **gap** |
| [At least Y units of compute went to safety research, with published results.](claims/safety-compute-allocation.md) | governance | positive | [flexible-usage-auditing](tracks/flexible-usage-auditing.md) |

## Recent findings

None yet. [Report one](workflows/report-a-finding.md).

## Sources

External references are in [`sources/`](sources). The agenda behind this map: [Petrie, Research Priorities for AI Compute Verification](sources/petrie-compute-verification-priorities.md). The external catalogue of mechanisms: [AI Verification Tech Map](sources/trustbutveri-tech-map.md).

## Workflows

- [Start a project](workflows/start-a-project.md)
- [Report a finding](workflows/report-a-finding.md)
- [Progress updates and demos](workflows/progress-and-demos.md)
