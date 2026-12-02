# Progressive Investment Research

**English** | [简体中文](README.zh-CN.md)

**Stop treating AI investment research as one-shot reports — maintain a rolling company & sector dossier that evolves as new filings and notes arrive.**

> **Maintenance Note:** This repository is an earlier Skill-only workflow kept on light maintenance as a lightweight Markdown reference. If you want a full workbench that keeps your evolving research thesis and operating assumptions in sync, check out **[research-studio](https://github.com/AlphaMao1/research-studio)** ([Live Sandbox Demo](https://research-studio-856206696998.us-central1.run.app)).

## Why "Progressive"?

Most AI research workflows are one-shot: you ask for a company deep dive, get a long memo, and when new earnings or channel checks arrive two weeks later, the whole conversation is gone and you start over.

Real fundamental investing doesn't work like that — it is **rolling and cumulative**. You read a filing today, hear something conflicting from an industry call next week, and revisit your thesis a quarter later.

**Progressive Investment Research** gives your AI agent a structured plain-text workspace (`dossier/`) so your research actually accumulates across sessions:

- **Pick up right where you left off** — `current-synthesis.md` always gives you a clean one-page snapshot of what you currently believe, what you know, where evidence conflicts, and what to check next.
- **Keep a clear trail of how your view changed** — every new batch of filings or notes updates the workspace cleanly and logs *why* your stance moved in `update-log.md`.
- **Track open questions & falsifiers** — unanswered questions and thesis-breakers stay front and center instead of getting buried in old chat threads.

```mermaid
flowchart LR
    IN["New Filings / Calls / Notes"] --> ABS["Absorb & Fact-Check"]
    ABS --> CM["current-synthesis.md<br/>Where Our View Stands Today"]
    ABS --> MOD["modules/ &amp; models/<br/>Evidence &amp; Calculations"]
    MOD --> REG["important-signals-assumptions.md<br/>Key Signals &amp; Assumptions Index"]
    ABS --> OQ["open-questions.md<br/>Open Questions &amp; Falsifiers"]
    ABS --> LOG["update-log.md<br/>How Our View Changed"]
```

## Quickstart

Install into Claude Code, Codex, Cursor, or any `SKILL.md`-compatible agent:

```bash
npx skills add AlphaMao1/progressive-investment-research
```

Then talk to your agent naturally:

```text
Initialize a research dossier for [company / sector]
Absorb these filings and call notes into our Current Model
What are our biggest open questions and thesis-breakers right now?
```

Includes a complete public-sector example in [`fixtures/ai-industry-chain-mini/`](./fixtures/ai-industry-chain-mini/).

---

## For AI Agents & Developers

### Dossier Workspace Layout

```text
dossier/
├── context.md            # Cold-start recovery & write-confirmation rules
├── current-synthesis.md  # Current Model (primary human entry point)
├── model-map.md          # Scope boundaries, analytical axes & module map
├── open-questions.md     # Open questions, watchlist & closed items
├── update-log.md         # Chronological judgment revision log
├── modules/              # Evidence modules & P0/P1 signal/assumption index
└── models/               # Formulas, parameters, scenarios & reproducible math
```

### Protocol Guardrails

1. **Numbers & Models Stay Explicit**: Key operating and financial figures must carry source types (filing / public data / estimate / inference) and verification status rather than getting blurred into prose. Formula-dependent logic lives in `models/` with explicit assumptions and falsifiers.
2. **Single-Source Signal Registry**: `modules/important-signals-assumptions.md` acts strictly as an index referencing canonical `row_id` entries or stable sections — never duplicating competing numbers.
3. **Stage Research Reports & Automated Checks**: Every substantive round outputs a self-contained Stage Research Report (evidence boundaries, reasoning, falsifiers, exact file diffs) and passes `scripts/validate_dossier.py`.

### Scaffolding & Validation CLI

Zero external dependencies (Python 3.10+ stdlib only, plain-text Markdown storage):

```bash
# Scaffold an empty dossier workspace
python scripts/scaffold_dossier.py --target ./my-dossier

# Validate dossier structure, indexes, and internal links
python scripts/validate_dossier.py ./my-dossier
```

### FAQ

- **Does it require paid APIs or external databases?** No — everything lives in local plain-text Markdown files with zero-dependency Python helper scripts.
- **How does this relate to `research-studio`?** `progressive-investment-research` is the earlier lightweight Markdown Skill focused on rolling research dossiers; **[research-studio](https://github.com/AlphaMao1/research-studio)** builds on the same fundamental philosophy with a full visual workbench, operating model lab, and sandboxed review workflow.

---

Part of [investment-ai-lab](https://github.com/AlphaMao1/investment-ai-lab) · More projects at [github.com/AlphaMao1](https://github.com/AlphaMao1) · [MIT License](LICENSE).
