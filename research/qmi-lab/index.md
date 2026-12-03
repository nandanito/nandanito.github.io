---
layout: page
title: QMI Lab
excerpt: "Quantum & Machine Intelligence Laboratory — independent research on intelligence, learning, and representation across classical and quantum computation."
modified: 2026-11-11
---

<p class="status status--active">Active. Two studies have results in hand and no preprint yet; the first written output will be a methods note, in preparation. Two open-source systems are released. Earlier preprint dates on this page (Q3 and mid-2026) were missed and have been removed.</p>

QMI Lab — Quantum & Machine Intelligence Laboratory — is an independent research lab studying intelligence, learning, and representation across classical and quantum computation. It is a single-researcher operation, organized around three research pillars, a small set of operating principles, and a systems track that turns the lab's questions into working software. Web presence: [qmilab.com](https://qmilab.com).

## Why it exists


There is a methodological vacuum where machine intelligence research and quantum computing overlap. Quantum machine learning has accumulated a literature with weak classical baselines, undisclosed shot budgets, and overclaimed advantages — well-documented now in recent QML methodology reviews. Classical world-models research has its own evaluation crisis: most metrics measure prediction accuracy or reconstruction loss, not whether a model has learned transferable, physically meaningful structure. And the broader question — what are the right scientific questions at the quantum-AI frontier — is largely undertheorized.

QMI Lab's stance is that these gaps don't get fixed by faster compute or larger models. They get fixed by better questions, stronger baselines, honest reporting, and patient agenda-setting work.

## Operating principles

- **Intellectual honesty above all** — including reporting negative results.
- **Rigor earns the right to speculate.** Pillar III work is grounded in Pillars I and II, not the other way around.
- **Classical foundations before quantum aspirations.**
- **Questions over answers** — agenda-setting work matters as much as benchmark wins.
- **Breadth through depth** — one researcher can credibly span quantum, classical ML, and world models only by going deep on each, not by skimming.

## Pillar I — Foundations of Machine Intelligence

*Classical, publish-now. Methodological work that does not depend on quantum hardware. The skeptic's pillar: if you cannot beat strong classical baselines, you cannot make claims about quantum advantage.*

**Active project: Cross-Lingual Transfer Through Romanization.** *Active; first result in hand, inference-only measurements running, fine-tuning planned, no preprint date committed.*

The question is when romanization buys enough tokenizer efficiency to outweigh the semantic damage it does, and whether that can be predicted from measurable properties of the language and the tokenizer. The design separates three factors that earlier work treats as one: script type, homophony rate, and the base model's prior exposure to the language. Each language is adapted with QLoRA under three conditions (native script, romanized, mixed), and evaluated with ambiguity probes that target the homophone collisions romanization introduces.

The first result needs no GPU. Across eleven tokenizers and five languages (Japanese, Hindi, Vietnamese, Mandarin, Korean), whether romanized text is shorter in tokens depends on the tokenizer's script coverage, not on the language. On the newest large vocabularies romanized text comes out longer than native script for all five, so any downstream benefit would have to come from the model's Latin-script prior, not from token savings. Inference-only probe measurements on 3B-class base models have started; QLoRA fine-tuning is planned behind a decision gate.

**Planned project: World Model Evaluation Methodology.** *Planned; no date committed.*

Evaluation frameworks that test for structured competence: counterfactual robustness, compositional generalization, causal abstraction, domain transfer. The framework should apply whether the world model is a classical RSSM or a quantum-enhanced encoder, which makes it the connector between Pillars I and III.

## Pillar II — Quantum Machine Intelligence

*Near-term, benchmark-driven. Hybrid quantum-classical systems, with explicit resource accounting and matched comparisons across all three cost axes (classical parameters, circuit evaluations, total training cost).*

**Active project: Benchmarking Quantum-Circuit Classification Heads on Frozen Text Encoders.** *Active; calibration phase complete, methods note in preparation, no submission date committed.*

A benchmark study, not a system claim. A pretrained sentence encoder is frozen, and small classification heads are compared at matched parameter counts: linear, MLP, matrix-product-state (MPS) tensor network, and parameterized quantum circuit (PQC). The MPS head is mandatory wherever a PQC head appears, because a shallow circuit and a small tensor network express much of the same thing. Hypotheses and decision gates were registered before the first runs. The first gate then failed twice, the protocol was amended in the open with the results known, and the second-phase analyses were frozen before the MPS runs. Everything so far runs on simulators; no hardware results are claimed.

**Current state.** The calibration task (SST-2, five seeds per configuration) is complete, including the MPS comparator. The result is mostly negative:

- The linear head stays ahead of every nonlinear head, quantum or classical.
- The trained circuit showed no demonstrated gain over the same circuit left frozen. The pre-registered trainability gate failed on that criterion twice.
- Under a non-inferiority rule fixed before the comparison, the 4-qubit circuit head came out within a 2-point margin of the matched MPS and MLP heads (80.3% test accuracy against 79.6% and 78.8%, on 872 test rows, at about a hundred head parameters each). That is a statement about one benchmark, the remaining gate criteria were not run, and the circuit head cost about two million simulated circuit evaluations per seed where the classical heads cost none.

SST-2 is calibration, not evidence of quantum utility in either direction. The cross-lingual tasks (XNLI, then Hindi and Bengali sentiment with romanization) follow in 2027. The write-up comes first as a methods note on what the validation split did and did not measure, with the negative result reported as the result. Submission depends on a gate of its own, including a full artifact bundle.

## Pillar III — Quantum World Models

*Long-horizon, agenda-setting. Position-paper and evaluation-framework work mapping where quantum representation might matter for world models, without claiming premature experimental results.*

**Planned project: Toward Quantum World Models, A Research Agenda.** *Planned; no date committed.*

Position paper. A taxonomy of domains where quantum world models might offer advantages over classical approaches (molecular dynamics, many-body systems, quantum materials), evaluation frameworks for quantum-state world models, and concrete benchmark proposals for physically grounded domains. Drafting waits on the Pillar II write-up, which supplies the empirical grounding.

## Systems — agent infrastructure

*Open source. Working software that applies the lab's question (how observation becomes belief, and belief becomes action) to AI agents.*

**[Lodestar](https://github.com/qmilab/lodestar): a trust layer for AI agents.** *Released; pre-1.0, Apache 2.0, on npm.*

Lodestar wraps an agent and records the chain from observation to claim, evidence, belief, decision, action, and outcome in a replayable event log. A memory firewall decides which claims may become trusted beliefs, and a policy kernel holds high-impact actions for signed approval. The output is an answer to what the agent believed, where that belief came from, which action depended on it, and whether it was right. Docs: [qmilab.com/lodestar/docs](https://qmilab.com/lodestar/docs). Background on this site: [the question my coding agent couldn't answer](/writing/the-question-my-coding-agent-couldnt-answer/), [how Lodestar records what an agent believed](/writing/how-lodestar-records-what-an-agent-believed/), and [five rounds of adversarial review](/writing/what-five-rounds-of-adversarial-review-taught-me-about-my-own-design/).

**[Asterism](https://github.com/qmilab/asterism): a local-first runtime for many distinct agents.** *Released; pre-1.0, Apache 2.0, on npm.*

One install runs separate agents, each with its own memory, secrets, skills, workspace, and autonomy level. Agents are isolated by default and collaborate only over connections opened explicitly. The separation today is logical scoping, not hardened containment, and the project says so.

## Outputs

- [`qmilab/lodestar`](https://github.com/qmilab/lodestar): agent trust layer. *Public.*
- [`qmilab/asterism`](https://github.com/qmilab/asterism): multi-agent runtime. *Public.*
- `qmilab/quantum-nlp-hybrid`: Pillar II benchmark. *Private until the methods note and its artifact bundle are ready.*
- `qmilab/romanization-hypothesis`: Pillar I romanization study. *Private until the first write-up.*
- World-model evaluation and quantum world models: *planned, no public repository yet.*
- Preprints: *none yet.* The Pillar II methods note is first in line.

## Related work


Pillar-anchored references:

- **Bowles, Ahmed, Schuld** (2024) — *[Better than classical? The subtle art of benchmarking quantum machine learning models](https://arxiv.org/abs/2403.07059)*. The methodology critique Pillar II is built to answer.
- **Schuld, Sweke, Meyer** (2021) — *[Effect of data encoding on the expressive power of variational quantum-machine-learning models](https://arxiv.org/abs/2008.08605)*. Foundational work on encoding-as-inductive-bias.
- **DreamerV3** — Hafner et al., 2024, [arXiv:2301.04104](https://arxiv.org/abs/2301.04104). Reference for generative world model architecture.
- **V-JEPA / V-JEPA 2** — Bardes et al., Meta AI, 2024. Non-generative world model paradigm.
- **PennyLane** — Bergholm et al., 2022, [arXiv:1811.04968](https://arxiv.org/abs/1811.04968). Hybrid framework underlying the Pillar II experiments.
- **QLoRA** — Dettmers et al., 2023, [arXiv:2305.14314](https://arxiv.org/abs/2305.14314).
- **Llama 3.1** — Meta AI, 2024. Reference tokenizer and base-model family for the Pillar I romanization study.
- **World Models** — Ha & Schmidhuber, 2018, [arXiv:1803.10122](https://arxiv.org/abs/1803.10122). Foundational reference; RSSM lineage starts here.
- **Quantum simulation surveys** — Daley et al., 2022 (*Nature*); Georgescu et al., 2014 (*Reviews of Modern Physics*).
- **IQP and re-uploading encodings** — Havlíček et al., 2019, [arXiv:1804.11326](https://arxiv.org/abs/1804.11326); Pérez-Salinas et al., 2020.
