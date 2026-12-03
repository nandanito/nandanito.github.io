---
layout: page
title: Research
excerpt: "Independent research and open-source work across machine intelligence, quantum computing, and digital-asset infrastructure."
modified: 2026-11-11
---

Independent work across three fields, sharing one set of methodological commitments: staged design, explicit decision gates, adversarial review, and honest reporting, negative results included. Two examples of the last point: the [QMI Lab benchmark](/research/qmi-lab/#pillar-ii--quantum-machine-intelligence), whose calibration result is mostly negative, and the [AstroLLM retrieval notes](/writing/notes/), which report the experiments that lowered my own scores.

<div class="card-grid">

  <article class="card">
    <h2 class="card-title">Machine intelligence</h2>
    <ul class="card-list">
      <li><a href="/research/astrollm/">AstroLLM</a>: a retrieval-grounded copilot for astronomy, wired to NASA ADS and SIMBAD, that cites what it retrieved and abstains when retrieval is weak. <span class="status status--active">Active development</span></li>
      <li><a href="/research/qmi-lab/#systems--agent-infrastructure">Lodestar and Asterism</a>: open-source agent infrastructure from QMI Lab. A trust layer that records what an agent believed and why it acted, and a runtime for many separate agents. <span class="status status--active">Released, pre-1.0</span></li>
    </ul>
  </article>

  <article class="card">
    <h2 class="card-title">Quantum computing</h2>
    <ul class="card-list">
      <li><a href="/research/qmi-lab/">QMI Lab</a>: a benchmark of quantum-circuit classification heads against matched classical and tensor-network heads. The calibration result is mostly negative and is being written up as a methods note. <span class="status status--in-prep">In preparation</span></li>
      <li><a href="https://github.com/nandanito/slh-dsa-zig">slh-dsa-zig</a>: the post-quantum signature standard SLH-DSA (FIPS 205) in pure Zig, with a <a href="/slh-dsa-zig/">guide</a> to how the scheme works. <span class="status status--active">Public, unaudited</span></li>
    </ul>
  </article>

  <article class="card">
    <h2 class="card-title">Digital-asset infrastructure</h2>
    <ul class="card-list">
      <li><a href="/writing/amounts-not-relationships/">Confidential transfers on the XRP Ledger</a>: what XLS-96 hides and what it leaves visible, established by running a reference application. <span class="status status--active">Published</span></li>
      <li><a href="https://github.com/nandanito/evm-confidential-positions">Zeto on Paladin</a>: the EVM counterpart of the same study. <span class="status status--in-prep">Write-up in preparation</span></li>
      <li><a href="/writing/quantum-safe-custody/">Quantum-safe custody</a>: where post-quantum migration meets digital-asset custody. <span class="status status--active">Published</span></li>
    </ul>
  </article>

</div>

Project pages: [AstroLLM](/research/astrollm/) and [QMI Lab](/research/qmi-lab/). The [/now/](/now/) page tracks current state month to month.
