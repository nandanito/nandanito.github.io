---
layout: page
title: Now
excerpt: "What I'm focused on right now."
modified: 2026-11-11
---

<p class="now-meta">Last updated <time datetime="2026-11-11">11 November 2026</time>. Updated roughly monthly. This page follows the <a href="https://nownownow.com/about">/now page convention</a>.</p>

## Day job

- **SettleMint**: Director, Digital Assets. Solutions architecture and pre-sales across Japan and Germany.

## Research

- **[AstroLLM](/research/astrollm/)**: the retrieval foundation is built and ablated end to end, and Copilot v0 exists as of 2 November: the base model behind a command-line chat with the retriever, SIMBAD object lookup, live ADS search behind a flag, and a guard that rejects citations to papers that were never retrieved. Nothing is fine-tuned yet. Current work is reviewing logged conversations against an error taxonomy, then authoring the evaluation set and running baselines. The project runs on milestones now, not calendar dates; the earlier Q3 2026 beta target was missed and I have dropped it.
- **[QMI Lab](/research/qmi-lab/), hybrid quantum-classical NLP**: a benchmark study of small parameterized-quantum-circuit classification heads against matched linear, MLP and tensor-network (MPS) heads on a frozen text encoder. The calibration phase on SST-2 is complete over five seeds, with the MPS comparator included. The result so far is mostly negative: the linear head stays ahead of every nonlinear head, and training the circuit showed no demonstrated gain over leaving it frozen. It gets written up as a methods note first. The cross-lingual tasks follow in 2027.
- **QMI Lab, romanization and cross-lingual transfer**: the first result is a tokenizer-level analysis across eleven tokenizers and five languages, measuring when romanized text is shorter or longer than native script in tokens. Inference-only measurements on small open models have started; fine-tuning comes after the next gate.

## Open source

- **[Lodestar](https://github.com/qmilab/lodestar)**, a trust layer for AI agents: what an agent believed, where the belief came from, which action depended on it, and whether it was right. Published on npm, with docs at [qmilab.com/lodestar/docs](https://qmilab.com/lodestar/docs).
- **[Asterism](https://github.com/qmilab/asterism)**, a local-first runtime for running many distinct agents from one install, each with its own memory, secrets, skills and autonomy level. Current work is on explicit collaboration between agents.
- **[slh-dsa-zig](https://github.com/nandanito/slh-dsa-zig)**, SLH-DSA (FIPS 205) in pure Zig. It passes the NIST ACVP vectors for all twelve parameter sets and has not been audited; the [guide](/slh-dsa-zig/) explains how the scheme works.
- **Confidential digital assets**: two studies of what confidential-token systems actually hide, established by running them. [XLS-96 on the XRP Ledger](https://github.com/nandanito/xrpl-confidential-positions) ([write-up](/writing/amounts-not-relationships/)) and [Zeto on Paladin](https://github.com/nandanito/evm-confidential-positions) for the EVM side.

## Writing

- The array-thinking series, from J to q/kdb+ with every example executed: four of five articles are out, starting with [Array thinking, all the way to q](/writing/array-thinking-all-the-way-to-q/).
- Next: the methods note above, and a write-up of the EVM confidential-assets study.

## Reading

- Bowles, Ahmed, Schuld (2024), *[Better than classical? The subtle art of benchmarking quantum machine learning models](https://arxiv.org/abs/2403.07059)*. Still the paper the QMI Lab benchmark is built to answer.
- NIST FIPS 205, *[Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final)*.

## On the side

- **[CrossMono](https://github.com/nandanito/crossmono)**, reading-first firmware for the M5Stack PaperMono e-paper devices, built on CrossPoint Reader. Version 0.1.0 is out and installs from the browser.

## Where

Currently in Tokyo; Stuttgart for family and work travel.
