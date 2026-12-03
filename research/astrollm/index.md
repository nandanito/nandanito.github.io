---
layout: page
title: AstroLLM
excerpt: "Domain-specialized retrieval-grounded language model for astronomy and astrophysics."
modified: 2026-11-11
---

<p class="status status--active">Active development. Copilot v0 runs locally as of 2 November 2026; nothing is fine-tuned yet and there is no public beta. Milestone-based, with no calendar dates.</p>

AstroLLM is an independent research and engineering project building a domain-specialized, retrieval-grounded, tool-integrated language model family for astronomy and astrophysics. Differentiated from existing astronomy LLMs not by training scale but by deep integration with the databases astronomers actually use — NASA ADS, SIMBAD, and the NASA Exoplanet Archive — and by an evaluation suite designed to test research workflow competence, not knowledge recall.

## Why this matters

The astronomy LLM landscape has a gap. Frontier general-purpose models hallucinate paper citations and conflate astronomical objects — a SIMBAD alias collision is enough to confuse them. Domain-specialized models like AstroSage 8B and 70B (AstroMLab) have demonstrated that targeted training can match or exceed frontier models on knowledge benchmarks, but they operate as isolated Q&A systems with no live connection to the databases astronomers query in daily research.

NASA ADS holds 15M+ publications. SIMBAD catalogs 20.5M astronomical objects with a deep alias graph. The NASA Exoplanet Archive tracks 5,700+ confirmed planets and tens of thousands of candidates. None of this is in any LLM's training data with the freshness or completeness research demands, and none of it is queried correctly by general-purpose retrieval. The opportunity is to build a system where the LLM is the interface, not the source — every factual claim traces back to a specific paper via ADS bibcode, every object reference resolves through SIMBAD's alias graph, every workflow uses Astropy and astroquery the way researchers do.

The harder problem is evaluation. Existing astronomy LLM benchmarks (AstroMLab-1, Astro-QA) measure recall of astronomy knowledge. They don't measure whether a model can find a relevant paper in ADS, route a query through the right tool, or abstain when retrieval comes back weak. That last point — calibrated abstention — is where most retrieval-augmented systems fail and where evaluation is hardest. Building the evaluation suite alongside the model is part of the project, not a downstream concern.

The audience is graduate students and early-career researchers, with audience-adaptive explanation depth. Not a frontier-lab demo; not a benchmark-chasing exercise. A useful tool for the people doing the work.

## Methodology

**System first, training second.** The current plan (Plan Revision 2, adopted 2 November 2026) puts a working retrieval-grounded copilot on the base model before any fine-tuning, so that every later training run is measured against "base model plus retrieval" and has to earn its place.

**Base models.** Qwen3.5-4B and Qwen3.5-9B, chosen for permissive licensing, strong baseline reasoning, and long-context handling on consumer hardware. Gemma 4 E4B is an optional second track if budget allows. Adaptation, when it starts, is QLoRA.

**Retrieval.** Hybrid sparse and dense recall over NASA ADS abstracts: BM25 and dense embeddings combined by reciprocal rank fusion, with a stage-1 pool of 100 and the top 30 passages delivered to the model. Three experiments ablated this end to end; the bottleneck they identified is fusion ranking, not recall depth. Cross-encoder reranking, SPECTER2 embeddings, and query widening are deferred to a post-beta retrieval cycle.

**Grounding.** The copilot answers in a fixed format with ADS bibcodes, abstains under an explicit grammar when retrieval is weak, and passes through a citation guard that rejects any bibcode that was not in the retrieved set. The guard currently checks membership only; whether the cited paper supports the claim is the job of a claim-support verifier that is not built yet.

**Evaluation.** A four-track suite, designed alongside the system. Track 1: grounding and citation accuracy. Track 2: tool routing correctness. Track 3: abstention under weak retrieval. Track 4: pedagogical quality and audience-adaptive explanation depth. The evaluation set is authored by a teacher model and verified by hand, span by span, before any model is scored on it.

**Process.** Experiments are pre-registered with hypotheses and kill criteria before they run. Each plan revision goes through adversarial review by independent AI models (a design check, not peer review) and is frozen on merge.

## Current state

- Retrieval foundation built and ablated end to end. *Done.*
- Copilot v0: Qwen3.5-9B behind a command-line chat, with the retriever, SIMBAD object lookup, live ADS search behind a flag, the abstention grammar, and the citation guard. *Done, 2 November 2026.*
- Review of 25 logged copilot conversations against an error taxonomy. *In progress.*
- Evaluation set authoring and base-model baselines, closed-book and with retrieval. *Next.*
- Claim-support verifier and a public evaluation set on HuggingFace. *Planned.*
- Training pilot with three pre-registered arms: prompted base model, supervised fine-tuning, and reinforcement fine-tuning with the verifier as reward. *Planned.*
- Public beta at astrollm.org. *Planned, after the training pilot. It ships fine-tuned weights only if they pass their gates; otherwise the base model with retrieval and tools.*

The four notes under [/writing/notes/](/writing/notes/) report the retrieval experiments as they happened, including the ones that lowered my own scores.

The earlier public-beta target of Q3 2026 was missed. The project paused twice in mid-2026, and the plan was rewritten around milestones with gates.

The four-tier model family (Nano through Ultra), AION-1 multimodal bridging (spectra, images, light curves), continuous arXiv ingestion, and a community API sit on the long-term roadmap and are out of scope for v1.

## Outputs

- **[github.com/astrollm/astrollm](https://github.com/astrollm/astrollm)**: retrieval pipeline, copilot, evaluation harness, research log and lab notes. *Public.*
- **[astrollm.org](https://astrollm.org)**: project site. *Live as a landing page; the beta is planned.*
- **Retrieval notes on this site**: [/writing/notes/](/writing/notes/). *Four published.*
- **Evaluation set v0 on HuggingFace**: queries, retrieved bibcode lists, claim-support and abstention labels. *Planned; nothing is published there yet.*
- **Fine-tuned weights**: *Planned, conditional on the training pilot.*
- **Workshop paper**: *Planned, no venue committed.*

## Related work


- **AstroSage 8B and 70B** — AstroMLab (de Haan et al., 2024+). State-of-the-art on AstroMLab-1 knowledge benchmark. AstroLLM differentiates on retrieval grounding and tool integration — AstroSage operates as isolated Q&A; AstroLLM is built around live database access.
- **AstroLLaMA** — Nguyen et al., 2023, [arXiv:2309.06126](https://arxiv.org/abs/2309.06126). Early astronomy LLM fine-tune on arXiv abstracts; demonstrated feasibility of domain adaptation but limited to abstract-level training and Q&A surface.
- **AION-1 / Multimodal Universe / Polymathic AI** — broader scientific foundation model program (2024+). Future bridging target for AstroLLM's multimodal track; AstroLLM positions as the language interface to that ecosystem.
- **AstroMLab-1 / Astro-QA** — measure knowledge recall but not retrieval competence, tool routing, abstention, or pedagogy. AstroLLM's four-track evaluation suite is designed to address these gaps.
- **QLoRA** — Dettmers et al., 2023, [arXiv:2305.14314](https://arxiv.org/abs/2305.14314). Efficient fine-tuning method underlying the training pipeline.
- **SPECTER2** — Singh et al., 2022. Scientific document embedding model; a candidate for the post-beta retrieval cycle, not part of the current pipeline.
