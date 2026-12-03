---
layout: page
title: CV
excerpt: "Curriculum vitae of Nandan Joshi — physicist working across machine intelligence, quantum computing, and digital-asset infrastructure."
modified: 2026-11-11
---

<div class="cv-identity">
  <p class="cv-tagline">Physics → Software → Quantum</p>
  <p>Physicist working across machine intelligence, quantum computing, and digital-asset infrastructure. Currently Director, Digital Assets at SettleMint (Tokyo). Independent research at <a href="/research/qmi-lab/">QMI Lab</a> and <a href="/research/astrollm/">AstroLLM</a>.</p>
  <p class="cv-contact"><a href="https://linkedin.com/in/NandanJoshi">LinkedIn</a> · <a href="https://x.com/nandanito">X</a> · <a href="https://github.com/nandanito">GitHub</a> · <a href="https://huggingface.co/cybernandan">HuggingFace</a></p>
</div>

## Education

**Diplom Physik — Georg-August-Universität Göttingen** <span class="cv-meta">Göttingen · 2001–2007</span>

Master's-equivalent integrated degree (German pre-Bologna system). Graduated with honors. Diplom thesis at the Institute for X-Ray Physics on X-ray absorption and scattering by small particles via classical Mie Theory, with comparison to Kinematic Scattering approximations used in synchrotron experimental analysis.

**Executive Program, Product Strategy — Northwestern Kellogg School of Management** <span class="cv-meta">Online · 2020</span>

Curriculum spanning opportunity analysis, business model design, agile product methodologies, go-to-market strategy, and product growth.

## Independent Research

**[QMI Lab](/research/qmi-lab/) — Quantum & Machine Intelligence Laboratory** <span class="cv-meta">2025 – present</span>

Independent research lab studying intelligence, learning, and representation across classical and quantum computation. Three pillars: foundations of machine intelligence, quantum machine intelligence, and quantum world models.

- **Quantum-circuit classification heads, benchmarked** — gated benchmark of parameterized quantum circuit heads against matched linear, MLP, and tensor-network (MPS) heads on a frozen text encoder. Calibration phase complete over five seeds with a mostly negative result; methods note in preparation.
- **Romanization and cross-lingual transfer** — tokenizer-level analysis across eleven tokenizers and five languages complete; inference-only model measurements running, fine-tuning planned.
- **[Lodestar](https://github.com/qmilab/lodestar)** — open-source trust layer for AI agents: a replayable record of what an agent observed, believed, and did, with a memory firewall and a policy kernel for approvals. TypeScript, Apache 2.0, published on npm.
- **[Asterism](https://github.com/qmilab/asterism)** — open-source local-first runtime for many distinct agents, each with separate memory, secrets, skills, and autonomy level. TypeScript, Apache 2.0, published on npm.

**[AstroLLM](/research/astrollm/) — Retrieval-grounded language model for astronomy** <span class="cv-meta">2025 – present</span>

Open-source research copilot for astronomy built on Qwen3.5 base models with retrieval over NASA ADS and live SIMBAD lookup. Hybrid BM25 and dense retrieval ablated end to end; a working copilot with an abstention grammar and a citation guard; pre-registered evaluation and training pilots with kill criteria. Fine-tuning has not started.

**Post-quantum cryptography** <span class="cv-meta">2026 – present</span>

**[slh-dsa-zig](https://github.com/nandanito/slh-dsa-zig)** — pure-Zig implementation of SLH-DSA (FIPS 205), the stateless hash-based signature standard. Passes the NIST ACVP vectors for all twelve parameter sets; constant-time checks on key generation and signing (Valgrind, x86-64); not audited. Ships with a [guide](/slh-dsa-zig/) that teaches the scheme from the standard.

**Confidential digital assets** <span class="cv-meta">2026 – present</span>

Reproducible studies of what confidential-token systems hide and what they leave visible, established by running reference applications with every claim traced to evidence: [XLS-96 Confidential MPTs on the XRP Ledger](https://github.com/nandanito/xrpl-confidential-positions) ([write-up](/writing/amounts-not-relationships/)) and [Zeto on Paladin](https://github.com/nandanito/evm-confidential-positions) on the EVM side. Devnet only.

## Work Experience

**Director, Digital Assets — SettleMint** <span class="cv-meta">Tokyo · Dec 2022 – present</span>

Director title since May 2025; entry covers the SBM-to-Director progression. Leads solutions architecture and technical pre-sales for the digital-asset platform across Japan and Germany.

Selected engagements:

- **Sony Bank** — solution architecture for the bank's first stablecoin issuance, with decentralized identity infrastructure satisfying Japanese regulatory requirements.
- **Kawasaki Heavy Industries** — data-integrity alert system for operational records.
- **OCBC Bank** (Singapore & China) — three-year on-premise platform implementation with sustained training for 400+ staff.
- **Standard Chartered** — on-prem digital-asset infrastructure architecture and implementation.
- **Islamic Development Bank Institute** (Jeddah) — solution architecture for a patented Sharia-compliant trading mechanism.

Conducted enterprise training programs for Fujitsu, MKI (Mitsui), SMFL (Sumitomo), and the Central Bank of Nigeria. Established the standardized technical pre-sales process adopted across SettleMint's regions.

**Senior Business Manager & Solution Architect — SettleMint** <span class="cv-meta">Stuttgart · Oct 2021 – Dec 2022</span>

Joined the solutions architecture team for technical pre-sales and enterprise client architecture across DACH. Designed integration patterns connecting SettleMint's platform (Ethereum, Hyperledger Fabric, Corda) to enterprise financial systems, payment infrastructure, and identity providers.

Selected work in this period: advisory architecture on a Coca-Cola Hellenic Metaverse sustainability initiative, and early-stage architecture support for OCBC and Standard Chartered ahead of the Asia-Pacific expansion.

**Consultant / Senior Software Engineer — targens GmbH** <span class="cv-meta">Stuttgart · Nov 2018 – Sep 2021</span>

targens was the IT product and services subsidiary of LBBW; acquired by GFT Technologies in 2023. Engineering, product strategy, and integration architecture for enterprise distributed-ledger products in banking and capital markets.

Selected work:

- **DLT2Pay** — integration architecture connecting distributed-ledger networks (Ethereum, Corda) to traditional payment infrastructure (SEPA, Swift, TARGET2).
- **mySaveID** — interoperable identity module bridging targens's trusted-provider-based decentralized identity product to the Hyperledger ecosystem (Indy/Aries with Bosch, Fabric).
- **mySaveDOCS** — on-premise decentralized information management product.
- **Banking specialty tools** — IBM Mainframe data anonymization for GDPR compliance and document-originality verification for DLT-based ABCP issuances.

**Founder — GoCoppia** <span class="cv-meta">Frankfurt · Oct 2015 – Sep 2021</span>

Long-running independent exploration of cross-border financial infrastructure concepts, held alongside primary engineering and consulting engagements during this period. Concluded ahead of full focus on enterprise digital-asset architecture work at SettleMint.

**Director of Technology / Secretary — Jan Dhan Co-operative Credit Society Ltd.** <span class="cv-meta">Mumbai · May 2017 – Nov 2018</span>

Co-founded a cooperative and microfinance banking institution serving underbanked populations; led technology and operations during the inception period. The institution continues to operate today.

Selected work:

- **Branchless hybrid architecture** — designed and implemented the institution's nationwide service model using India Stack primitives (Aadhaar, UPI, AePS, BharatQR) and standard payment rails (NEFT, RTGS, IMPS).
- **Product design** — cooperative deposit and credit products focused on sustainable organic growth in microfinance segments.
- **M&A and portfolio integration** — brokerage acquisition, NBFC integration, and the transfer of securitised credit portfolios from external holdings.

**CEO / Co-Founder — Transelektra** <span class="cv-meta">Mumbai · Aug 2015 – Oct 2018</span>

Co-founded a sustainable-energy solutions provider for residential and SME customers. Oversaw design, engineering, and project execution for solar installations including 100kW+ commercial systems. Established procurement guidelines, secured Net Metering approvals, and implemented a quality-assurance framework end-to-end.

**Technical Consultant / Developer — SUMO Instruments** <span class="cv-meta">Mumbai · Apr 2015 – May 2016</span>

Led software architecture for an IoT telemetry system on Smart Fuel Tankers — on-device firmware, cloud monitoring platform, and a full-stack web prototype for operations dashboards. Implemented OTA control for connectivity-limited rural environments.

**Co-Founder — Zamosa** <span class="cv-meta">Münster · Jun 2013 – Jan 2014</span>

Mobile-marketing platform for European offline apparel retailers. Built a location-based recommender system using location, demographic, preference, and behavioral signals, plus campaign-targeting predictive analytics. Implemented an early Bluetooth Beacon-based loyalty mechanism in 2013, ahead of mainstream commercial adoption.

**Co-Founder — Voicedrop** <span class="cv-meta">Münster · May 2012 – May 2013</span>

Interactive communication platform for educational use cases. Co-developed a patent-pending browser-native media format using WebRTC, capturing live in-browser interactions at file sizes roughly 50× smaller than equivalent video. Co-authored the business cases and plan that secured angel funding.

## Earlier Research

**DFG Doctoral Research Fellow — Institut für Astrophysik, Göttingen** <span class="cv-meta">Göttingen · Jun 2007 – May 2012</span>

Doctoral research on a Deutsche Forschungsgemeinschaft fellowship. Studied stellar rotation and magnetic activity in late-type stars — specifically M-dwarfs, the primary hosts of habitable-zone exoplanet candidates.

Selected work:

- **Observational astrophysics** — multiple campaigns at European Southern Observatory facilities in Chile, collecting high-resolution spectroscopic data on target stars.
- **Spectroscopic data analysis pipelines** — custom IDL tools for spectrum reduction, activity indicators, and rotational broadening measurements.
- **Scientific communication** — public lectures and a newspaper article on astrophysics for general audiences.

Output: peer-reviewed paper in *The Astronomical Journal* (Reiners et al. 2012, see Publications).

**Research and Teaching Assistant — Department of Physics, Göttingen** <span class="cv-meta">Göttingen · Dec 2004 – May 2007</span>

Pre-doctoral period at the Department of Physics, spanning research at the Institute for X-Ray Physics and undergraduate teaching. X-ray scattering work using analytical (Ray Theory) and numerical (Mathematica) approaches with applications in material sciences and biophysics; carried into the Diplom thesis on X-ray absorption and scattering by small particles via classical Mie Theory.

**Scientific Assistant — Institut für Zoologie und Anthropologie, Göttingen** <span class="cv-meta">Göttingen · Jul 2003 – Jan 2004</span>

DFG-funded research project — animalbase.org — an open scientific resource for historical zoological literature and species descriptions. Designed the underlying database and built a custom expert-crowdsourcing web platform (Apache Tomcat, JSP, Oracle RDBMS) for distributed taxonomic contribution. Co-developed the integration with the Göttingen State and University Library's ancient-literature digitization project — bridging historical zoological texts and structured taxonomic data, in what would now be called scientific knowledge graph work.

**Research Assistant — Max Planck Institute for Dynamics and Self-Organization** <span class="cv-meta">Göttingen · Nov 2002 – Jul 2003</span>

Nonlinear dynamics group.

Selected work:

- **Reinforcement learning for artificial-muscle systems** — developed Q-learning agents controlling simulated artificial-muscle architectures, with the underlying biomechanical dynamics modeled through Lagrangian mechanics. Reinforcement learning combined with classical mechanics, in 2002 — more than a decade before deep RL and close to two decades before physics-informed ML emerged as named research areas.
- **Pattern recognition** — collaborated on pattern-matching work inspired by the feline visual cortex, contributing to the institute's broader research on pattern formation in biological and computational systems.

## Publications

**Reiners, A., Joshi, N., Goldman, B.** *A Catalog of Rotation and Activity in Early-M Stars.* The Astronomical Journal, **143**, 93 (2012). [ADS](http://adsabs.harvard.edu/abs/2012AJ....143...93R)

Catalog of 334 M dwarfs with high-resolution optical spectra for 206 targets, projected rotational velocities (vsin i), and Hα emission measurements. Statistical study of the rotation–activity relationship across the boundary to full convection.

## Languages

- **Native or bilingual:** German, English, Marathi, Hindi
- **Limited working proficiency:** Spanish
- **Elementary proficiency:** Japanese

## Honors

**Best Technical Implementation — Blockchain Hackathon Stuttgart** <span class="cv-meta">Feb 2019</span>

Won at the largest blockchain hackathon in Germany. Project: *authenticity-proof* — document-originality verification using distributed ledger technology. Team prize: €3,000.

**First Prize — One Universe Haeckathon, æternity Blockchain Network** <span class="cv-meta">Sep 2019</span>

Won the annual flagship hackathon for the æternity Blockchain Network. Team submission with kryptokrauts.

## Certifications

- **Corda Certified Developer** — R3 (Dec 2018)
- **IBM Blockchain Foundation Developer** — IBM (2018)
- **Advanced MEDDPICC®** — MEDDIC Academy (Sep 2023)
- **Financial Development and Financial Inclusion** — IMFx on edX (Aug 2020)
- **Introduction to Aerospace Engineering: Astronautics and Human Spaceflight** — MITx on edX (Aug 2020)
- *In progress:* **IBM Qiskit Developer Certification**

## Skills

Solution Architecture · Digital Assets · Machine Learning · Quantum Computing · Reinforcement Learning · Large Language Models · AI Agent Infrastructure · Post-Quantum Cryptography · Computational Physics · Distributed Ledger Technology · Decentralized Identity · Knowledge Graphs · Software Architecture · Cross-Border Payments · Pattern Recognition · Numerical Methods
