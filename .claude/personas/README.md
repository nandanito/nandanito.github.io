# Personas

These briefs are for Claude Code sessions working on nandan.me. A session is told to act as one persona when drafting or reviewing site content. Each persona points to `CLAUDE.md` and `_drafts/linkedin-locked-content.md` as authoritative and restates only the rules it enforces mechanically. They exist because the site has two recurring problems: status pages drift away from the repos, and the headline (quantum machine learning) is narrower than the shipped evidence (agent trust tooling, post-quantum signatures, confidential-asset studies, an honest negative benchmark result).

| Persona | When to invoke | Output |
|---|---|---|
| `brand-strategist.md` | Before changing what the site headlines, lists, or omits; before adding a project or field | Decision record (options, tradeoffs, reversibility, hand-offs) |
| `site-writer.md` | Drafting Home, Research, Now, CV, or excerpt copy | Draft plus facts-used list, open questions, em-dash count |
| `claims-auditor.md` | After drafting; monthly for /now/; whenever a repo changes state | BLOCK / REVISE / PASS report with sources consulted |
| `employer-and-hold-reviewer.md` | After drafting, on every change that ships | PASS / BLOCK report; any FAIL blocks |
| `hiring-reader.md` | Last, on the rendered site; one lens per run | Report per lens: 30-second test, 2-minute test, tab-close points |

## Recommended order

1. Strategist decides what the change is and who it serves.
2. Writer drafts to that decision.
3. Claims-auditor checks facts, dates, links, and status against repos.
4. Employer-and-hold-reviewer checks the hold, employment compatibility, and banned wording.
5. Hiring-reader reads the built result, once per lens (quantum-AI, frontier AI lab, digital assets).

Fixes go back to the writer, then through steps 3 to 5 again. Reviewers report; they do not rewrite.

## Invoking

"Acting as the claims-auditor persona in `.claude/personas/claims-auditor.md`, audit `research/astrollm.md` and report in the specified format."
