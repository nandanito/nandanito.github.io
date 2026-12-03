# CLAUDE.md

Operating contract for Claude Code (claude.ai/code) when working on `nandan.me`. Read this in full before making changes — the constraints in §Hard constraints are non-negotiable.

## What this site is

`nandan.me` is the canonical identity hub for **Nandan Joshi** — physicist, independent researcher, and engineer working at the intersection of physics, AI, and quantum computing. The site is being rebuilt (April 2026) from a dormant 2013-era personal blog into a focused professional hub aligned with a deliberate career repositioning toward quantum machine learning, scientific AI, and frontier AI lab roles.

This is **not** a redesign for aesthetics. It is brand strategy. Treat editorial and structural decisions accordingly.

## Audience priority (in order)

1. Hiring managers at quantum + AI companies — SandboxAQ, IBM Quantum, IQM, Quantinuum, Pasqal, Xanadu, QunaSys, Multiverse Computing, Classiq, Q-CTRL, Terra Quantum, Kipu Quantum
2. Hiring managers and researchers at frontier AI labs — DeepMind, FAIR / AMI Lab (LeCun's group), NVIDIA Research, Anthropic, scientific-AI startups
3. Recruiters in deep tech (especially DACH and Japan markets)
4. Existing professional network across DACH, Japan, Singapore, India, Middle East
5. Researchers in quantum ML / scientific foundation models

A visitor arriving from LinkedIn / X / GitHub / HuggingFace should grasp the identity in ≤ 30 seconds and find depth-of-evidence within 2 minutes.

## Hard constraints (non-negotiable)

These rules override any other guidance, including user requests within a session unless the user explicitly states the underlying condition has changed.

### Source of truth: `_drafts/linkedin-locked-content.md`

The binding brand / CV content lives in `_drafts/linkedin-locked-content.md` — Nandan's "Career & Brand" Claude Desktop project file, mirrored into the repo. **Read it before drafting any CV, About, or positioning copy from scratch.** Constraints in that file are binding for site work too. The most important ones below are repeated for emphasis; the doc is authoritative for everything else.

### Always-binding rules (apply to staging AND public)

- **Never write "PhD" or "Dr." anywhere on the site.** Doctoral research did NOT result in awarded degree. The honest framing for the 2007–2012 period is "DFG-funded doctoral research in stellar astrophysics" or "DFG Doctoral Research Fellow." The awarded degree is **Diplom Physik** (Göttingen, 2007).
- **Identity is a physicist working across three named fields: machine intelligence, quantum computing, and digital-asset infrastructure** (updated 2026-05-18). Featured/headline copy on the home page, `/research/`, `/now/`, and any "what I do" framing names the three fields explicitly. The physics framing comes first ("physicist by training") because it is the underlying lens; the three fields are the working surface. Active job search runs across all three — frontier AI labs, quantum-AI companies, and senior digital-asset / digital-asset infrastructure roles — so headline copy should not depress any of the three. The tagline `Physics → Software → Quantum` is the visual short form and stays. Note: this supersedes the earlier "blockchain / digital-assets as complementary, never as headline" rule; the Quantputation / QubitHub hold (Site posture below) remains separate and unchanged.
- **Never claim planned research is published research.** Status badges on every research project must be honest: *Active development / In preparation / Planned / Archived*.
- **Never use founder-speak.** Banned phrases: *transformative, empower, unleash, paradigm shift, game-changing, boundary-pushing, bold, journey, passionate, thrilled, honoured, excited to share, just my two cents, leverage* (as a verb), *innovate, revolutionary, decentralised future*. No exclamation points in body copy. No emoji in headers.
- **Never use "learning in public"** (or `#LearningInPublic`, a `learning-in-public` slug or tag) in titles, headings, slugs, tags, excerpts or social copy. It reads as a graduate learning a trade; the intended framing is a practitioner publishing verified work, misses included.
- **Never break inbound links.** Every existing post URL must continue to resolve. Use `jekyll-redirect-from` (`redirect_from:` in front matter) when slugs change.
- **Never surface 2013-era content** in the live nav, RSS, sitemap, or homepage. Archived content lives at `/archive/` with `noindex,nofollow` and an "archived" banner.
- **Never add tracking scripts** that send user data to non-EU jurisdictions.
- **Never add external font CDN dependencies.** Host all fonts locally.
- **Never add social-share buttons** that load third-party JavaScript.

### Site posture (current, updated 2026-05-18)

`nandan.me` is treated as **publicly readable** for constraint purposes even before formal launch (a `noindex` + "URL not shared" approach is obscurity, not access control).

What this means for site content:

- **Quantputation: absent.** No mention, no link, no implication through any project name or relationship phrasing ("first product of", "scientific foundation of", etc.). Stays absent until Fachanwalt clearance.
- **QubitHub: absent.** No `/research/qubithub/` page, no link, no logo, no project entry. The page authored during the relaxation period has been moved to `_drafts/qubithub-page-draft.md` so the work is preserved without shipping. Stays absent until Fachanwalt clearance.
- **Home and `/research/` show work by field, not a three-project grid** (changed 2026-11-11). Three cards, one per named field (machine intelligence, quantum computing, digital-asset infrastructure), each listing shipped or active work with an honest status badge. The earlier third "Coming soon" tile in the developer-platform slot is retired: a placeholder next to shipped work read as the weakest card. Do not reintroduce a placeholder for held projects; they stay absent until clearance.
- **AstroLLM and QMI Lab: named freely.** Public-OK on their own terms. Nandan is the official researcher of record for both; writing and analysis under their research scope is squarely within his publishable identity.
- **Post-quantum cryptography, quantum-safe systems, quantum cryptanalysis (Shor's algorithm and successors), and the broader quantum-security topic area: in scope.** These topics are part of the quantum research surface AstroLLM and QMI Lab cover. Confirmed 2026-05-18; earlier sessions over-extended the Quantputation hold to cover the whole subject area, which was wrong. The hold applies to the **company name and product**, not to the research domain.
- **SettleMint, blockchain, DLT, distributed ledger** — fine in CV / work-history context. Digital-asset infrastructure is one of the three named fields (see the identity rule above).
- **Naming SettleMint partners by name (Fireblocks, Ripple Custody / Metaco, DFNS, Copper, etc.) in industry analysis: fine.** SettleMint does not provide custody services itself; it partners with the named providers. They are not competitors, so analytical writing that names them does not create employer conflict. Confirmed 2026-05-18.
- **Contact page non-availability line** ("Not currently available for new blockchain consulting engagements") **was dropped** per the brand review — reads as soft "I'm done with the field" signal that the SettleMint employer would notice; the Availability list itself carries the signal by what it doesn't include.

**If access control changes** (basic-auth / IP allowlist / Cloudflare Access added at the edge), revisit. With genuine access control in front of the domain, the staging posture becomes defensible — but even then, the QubitHub-Quantputation linkage paragraph on `/research/qubithub/` should stay out of the build because it's the durable legal exposure point.

## Voice and visual principles

- **Tone.** Measured, technically literate, intellectually honest. Physicist speaking to other technical people. State what Nandan actually does in concrete sentences.
- **Em dashes: sparingly.** Heavy em-dash use reads as AI-generated prose. Budget: at most 2 per 1,000 words of prose (minimum allowance 2 per post), and none in titles, excerpts, headings or figure captions. Default to commas, colons, parentheses or full stops; keep an em dash only where it carries a deliberate beat (a punchline, a turn). Never use paired dashes for a parenthetical aside. En dashes in ranges ("2–4") are fine. Enforced by `_tools/check_em_dashes.py`, which runs as a Claude Code PostToolUse hook (`.claude/settings.json`) on posts dated 2026-09-25 or later and on all `_drafts/`; run `python3 _tools/check_em_dashes.py --all` for a site-wide report. When importing an article from another repo, fix its dashes here and send the same edits back to the source repo so the next sync doesn't reintroduce them.
- **Tagline.** **`Physics → Software → Quantum`** — already in use on Nandan's CV PDF and LinkedIn profile, so the site stays consistent with those surfaces. Do not propose alternatives unless Nandan asks. ("Scientist & Venturer" is retired.)
- **Visual.** The handle "cybernandan" derives from cybernetics in the Wiener sense (information → knowledge). Solar-system-gold logo (`images/nannii-logo.png`) used sparingly. Monospace for code/technical metadata. Clean sans-serif for prose. Light mode default with a dark mode toggle.

## Personas

Working personas for site content live in `.claude/personas/` (see its `README.md`): `brand-strategist` decides what is headlined, `site-writer` drafts, then `claims-auditor`, `employer-and-hold-reviewer` and `hiring-reader` review. Status pages (`/now/`, `/research/*`, `/cv/`) drift from the project repos quickly; run the `claims-auditor` against the repos whenever they are edited, and roughly monthly for `/now/`.

## Information architecture (target state)

Navigation: `Home | Research | Writing | CV | Now | Contact`

- **`/` (Home)** — single-page identity hub. Identity block (name + tagline + 3–4 sentence positioning paragraph leading with physicist, then the three fields). Featured work: one card per field, each listing shipped or active work with status badges (see Site posture). Latest writing (3 most recent posts). Light footer with GitHub / HuggingFace / X / LinkedIn / Google Scholar.
- **`/research/`** — hub organised by the three fields, with two project sub-pages: `/research/astrollm/` and `/research/qmi-lab/`. Work without a sub-page (post-quantum cryptography, the confidential digital-asset studies) is listed on the index with links to its repository and write-up. Each sub-page carries: TL;DR / status badge / why it matters / methodology or product / current state / outputs / related work. The QMI Lab sub-page covers all three pillars (Foundations of Machine Intelligence, Quantum Machine Intelligence, Quantum World Models) and a Systems section for the open-source agent infrastructure (Lodestar, Asterism) as in-page sections; if the lab grows enough that these need their own pages, split later. The lab is named `QMI Lab` or `Quantum & Machine Intelligence Laboratory` — do not use "QMIL". Source briefs in `_drafts/`: `astrollm-project-brief.md`, `qmi-lab-project-briefs.md`; these date from early 2026, so check current state against the project repos before reusing them. There is no `/research/qubithub/` or `/research/quantputation/` page while the hold in Site posture stands; `_drafts/qubithub-brief.md` and `_drafts/qubithub-page-draft.md` stay unpublished.
- **`/writing/`** — long-form posts organized by theme (Quantum ML / Scientific AI / Physics × ML / Methodology / Project notes). Optional `/writing/notes/` sub-section for shorter notes, with its own feed at `/writing/notes/feed.xml`. Main `/feed.xml` covers everything except notes.
- **`/cv/`** — HTML CV. Order: Identity block → Education → **Independent Research** (new section, above Work Experience) → Work Experience (SettleMint and targens entries can name the companies; descriptions surface architecture/integration/delivery patterns first, blockchain framing second — so the visible identity stays physics/AI/quantum) → **Earlier Research** (Max Planck Q-learning/RL surfaced as a named entry, not as "Scientific Assistant") → Publications (visible placeholder; Reiners et al. 2012, *AJ* 143, 93 is the doctoral-period anchor) → Languages → Talks (only if real). Two PDF variants linked at top and bottom: `Nandan_Joshi_CV_Quantum_AI.pdf` (primary) and `Nandan_Joshi_CV_Digital_Assets.pdf` (fallback). **PDF source:** Phase 1 ships HTML-only; PDF variants land later. Nandan generates his CV with Typst — once he shares the Typst project layout / build instructions, add them to the `/cv/` README and check in a Typst pipeline so HTML and PDF stay in sync (Phase 2 candidate). **Source-of-truth content for CV copy lives outside the repo** in Nandan's "Career & Brand" Claude Desktop project (`LinkedIn_Locked_Content.md`); ask for the latest before drafting CV copy from scratch.
- **`/now/`** — Sivers-style `/now` page. Updated ~monthly. Lists current focus: what I'm building, reading, learning, and where I am physically. Displays last-updated date prominently. Critical freshness signal — without it the site looks dormant.
- **`/contact/`** — minimal. LinkedIn + X as preferred channels. No email surfaced. Availability for: research / engineering collaboration, conference talks, brief consulting calls. No non-availability line (dropped, see Site posture).

### URL preservation

The pre-rebuild routes (`/about/`, `/notes/`, `/blog/`, `/topics/`, `/resume/`, individual `/notes/<slug>/` and `/blog/<slug>/` post URLs) all have potential inbound links. Approach (locked):
- `/resume/` → 301 to `/cv/` via `redirect_from`.
- `/about/` → 301 to `/cv/` (CV replaces About in the new IA — confirmed; the Home identity block already covers the "who" question, so a separate About narrative is redundant).
- `/notes/` and `/blog/` index pages → deprecated; redirect to `/writing/`.
- Individual 2013 post URLs → resolve to their `/archive/` location via `redirect_from` in the moved post's front matter.
- `/blog/work-twice-as-hard-as-others/` → unpublished (deleted from working tree). Allow this URL to 404; do not redirect.

## Build & serve

```bash
bundle install                  # install dependencies (use Ruby 3.1.6 — see Versioning below)
bundle exec jekyll serve        # local dev server at http://localhost:4000 (live reload)
bundle exec jekyll build        # build static site to _site/
```

Changes to `_config.yml` require restarting the server.

## Deployment

Hosted on GitHub Pages. The `gh-pages` branch deploys automatically. Custom domain `nandan.me` is configured via the `CNAME` file. Verify the deploy mechanism (GitHub Actions vs default Pages build) before changing anything that touches the build pipeline.

## Architecture

### Theme & styling

- Remote theme: `mmistakes/so-simple-theme` via `jekyll-remote-theme` — layouts, includes, base styles come from the theme repo, not this repo. Last upstream release was Nov 2019; theme is effectively unmaintained.
- Custom skin: `assets/css/skins/purple.scss` — overrides theme color variables.
- To override a theme layout or include, copy it from the [so-simple-theme repo](https://github.com/mmistakes/so-simple-theme) into the corresponding local directory (`_layouts/` or `_includes/`). **Watch the include name carefully** — `jekyll-remote-theme` only resolves local overrides for the exact filename the theme calls. So-simple's head hook is `_includes/head-custom.html` (hyphenated, top-level), NOT `_includes/head/custom.html` (subdirectory). If you put your override in the wrong path, the theme's default silently wins.
- **Phase 1 decision:** stay on so-simple, customize via local overrides. **Future direction (Phase 3 candidate):** if local overrides accumulate substantially or we need theme-wide capabilities for Publications / Talks / Now-style pages, fork `mmistakes/so-simple-theme` to a Nandan-owned repo (e.g. `nandanito/so-simple-theme` or rename to `nandanito/cybernandan-theme`), publish, and switch `remote_theme:` in `_config.yml` to point at the fork. Do not silently migrate themes without raising the option for review.

### Content organization

Posts live in `_posts/`, currently in three subdirectories:
- `_posts/articles/` — longer-form articles (front matter `category: notes`)
- `_posts/blog/` — personal blog posts (front matter `category: blog`)
- `_posts/examples/` — sample/demo posts (kept as theme references, not published in nav)

The category in front matter — not the subdirectory name — determines which section page lists the post.

After the Phase 1 archive migration, all 2013 posts under `_posts/articles/` and `_posts/blog/` will move to `_posts/archive/` with `category: archive`, and the `/notes/` and `/blog/` indices will be deprecated in favor of `/writing/`.

### Post front matter pattern (current)

```yaml
---
layout: post
title: "Post Title"
excerpt: "Short description"
modified: YYYY-MM-DD
category: notes    # or: blog, archive (after rebuild)
tags: [Tag1, Tag2]
comments: true
share: true
---
```

Use `<!--more-->` to mark the excerpt break point.

### Data files

- `_data/navigation.yml` — site navigation menu items (will be rewritten in Phase 1)
- `_data/authors.yml` — author metadata (single author: `nandan`)

### Key config (`_config.yml`)

- Permalink: `/:categories/:title/`
- Pagination: 5 posts per page
- Markdown: kramdown with GFM input
- MathJax enabled
- Plugins: `jekyll-feed`, `jekyll-remote-theme`, `jekyll-include-cache`, `jekyll-sitemap`, `jekyll-gist`, `jekyll-paginate`. **Phase 1 will add `jekyll-redirect-from`** (verify it is in the GitHub Pages allow-list before relying on it; it is, as of github-pages 225).
- Local Ruby version: **3.1.6**. Ruby 3.2+ breaks Liquid 4.0.3 (which github-pages 225 locks) because `tainted?` was removed. Ruby 2.6 is too old for Bundler 2.3.11.

## Phasing

### Phase 1 (1–2 weeks)

New tagline + identity block on home page, archive 2013 posts (move to `/archive/`, noindex, banner, redirects), unpublish the Elon Musk blog post, rewrite About, build CV page with PDF link, set up Now page with first entry, create Research index with stub cards.

### Phase 2 (2–4 weeks after Phase 1)

Build out individual research project sub-pages from the briefs in `_drafts/` (`qmi-lab-project-briefs.md`, `astrollm-project-brief.md`). Build Writing index with category structure. Ship first long-form blog post. OG image generator template. The publication anchor available for any longer-form research-background copy (Home positioning, CV identity block, About-page-equivalent sections within `/cv/` or `/research/`) is **Reiners et al. 2012, *AJ* 143, 93** — Nandan's doctoral-period output, useful for establishing astronomy-domain credibility.

### Phase 3 (later)

Migrate to Astro if desired (consistency with AstroLLM stack). Activate Publications page once first preprint lands. Activate Talks page once speaking engagements happen. Reassess `al-folio` migration.

## Technical requirements

- **Performance.** Lighthouse ≥ 95 on all pages. No heavy JS frameworks.
- **Accessibility.** Skip-to-content links (already in current theme — preserve), proper heading hierarchy, alt text on all images, sufficient color contrast, working keyboard navigation.
- **SEO.** Proper `<title>` and `<meta description>` on every page. OpenGraph tags (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`) on every page. Schema.org `Person` markup on home and CV. `sitemap.xml` excludes `/archive/`. `robots.txt` allows everything except `/archive/`.
- **OG images.** Generated by a local SVG template generator (Liquid + an SVG template inside `_includes/og/` rendered to PNG at build time, or shipped as inline SVG). No external image-generation services — keeps everything inside the repo and the EU-hosted GitHub Pages build.
- **Privacy.** GDPR-respecting by default. **Phase 1 decision:** no analytics. Reassess with GoatCounter (self-hosted) or Plausible (EU-hosted) once traffic becomes interesting; the Now page is the primary freshness signal.
- **Email handling.** Nandan's email (`nandan@fastmail.net`) must NOT appear in any rendered output: not in HTML pages, not in the Atom/RSS feed (`<author><email>` element), not in OG/Schema metadata, not in post bylines. If a Jekyll/theme component requires an email field for plumbing, use a `noreply@nandan.me`–style stub. Include an explicit `_site/` grep for the real address as a build-time check.

## Success criteria (post-Phase 1)

A hiring manager at SandboxAQ landing on `nandan.me` from a LinkedIn click should within 30 seconds:
1. Understand this is a physicist working on quantum + AI
2. See evidence of independent research (QMI Lab, AstroLLM)
3. Find a way to read recent technical writing (or see the placeholder for it)
4. Find a way to contact / view the CV

Within 2 minutes they should be able to:
1. Read the QMI Lab pillars and at least one project deep-dive (Phase 2 deliverable)
2. Download the Quantum + AI version of the CV
3. Click through to GitHub (`nandanito`) and find at least one well-documented public artifact
