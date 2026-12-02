# Progressive Investment Research

**English** | [简体中文](README.zh-CN.md)

**Maintain ongoing company, sector, and technology research as a recoverable, auditable, cumulative cognitive model (`dossier` Agent Skill).**

MIT License · Agent Skill (`SKILL.md`) · Python Validation Scripts

## Why It Matters

Real fundamental research is never a one-off report — it is an evolving judgment system. You read an annual filing today, encounter conflicting channel checks next week, and revisit your original thesis a month later. When updates scatter across chat logs and ad-hoc notes, context and definitions inevitably drift.

This skill structures ongoing work into a lightweight **`dossier`** centered on a human-recoverable **`Current Model`** answering five questions at a glance: **what we currently believe, what we know, what we do not know, where evidence conflicts, and what to verify next.**

```mermaid
flowchart LR
    IN["New Filings / Transcripts / Notes"] --> ABS["Incremental Absorption & Fact Check"]
    ABS --> CM["current-synthesis.md<br/>Current Model (Human Entry Point)"]
    ABS --> MOD["modules/ &amp; models/<br/>Evidence Modules &amp; Reproducible Models"]
    MOD --> REG["important-signals-assumptions.md<br/>Single-Source P0/P1 Signal Registry"]
    ABS --> OQ["open-questions.md<br/>Open Questions &amp; Falsifiers"]
    ABS --> LOG["update-log.md<br/>Judgment Revision Log"]
```

## Design Guardrails

1. **Numbers & Models as First-Class Facts**: Key operating and financial figures cannot be compressed into vague prose; each number records its source type (filing / public data / estimate / agent inference) and verification state, while formula-dependent judgments live in `models/` with explicit assumptions and falsifiers.
2. **Single-Source Signal & Assumption Registry**: `modules/important-signals-assumptions.md` acts strictly as an index pointing to canonical `row_id` entries or stable sections — never creating a second competing set of numbers.
3. **Transparent Stage Reports & Structural Validation**: Every substantive update emits a self-contained `Stage Research Report` (evidence boundaries, reasoning, falsifiers, and exact file diffs) and validates cleanly with `scripts/validate_dossier.py`.

## Core Dossier Layout

```text
dossier/
├── context.md            # Cold-start recovery & write-confirmation boundaries
├── current-synthesis.md  # Current Model (primary human entry point)
├── model-map.md          # Scope boundaries, analytical axes & module map
├── open-questions.md     # Open questions, watchlist & closed items
├── update-log.md         # Chronological judgment changes
├── modules/              # Evidence modules & P0/P1 signal/assumption registry
└── models/               # Formulas, parameters, scenarios & reproducible math
```

## Quickstart

### Install as an Agent Skill

Install via `skills.sh` or any `SKILL.md`-compatible agent host:

```bash
npx skills add AlphaMao1/progressive-investment-research
```

Then trigger naturally:

```text
Initialize a research dossier for [company / sector]
Absorb these filings and notes into our Current Model
What are our highest-conviction open questions and falsifiers right now?
```

### Built-In Scaffolding & Validation CLI

```bash
# Scaffold an empty dossier structure
python scripts/scaffold_dossier.py --target ./my-dossier

# Validate dossier structure, indexes, and internal links
python scripts/validate_dossier.py ./my-dossier
```

Includes a complete public-sector fixture in [`fixtures/ai-industry-chain-mini/`](./fixtures/ai-industry-chain-mini/).

## Comparison & FAQ

| Workflow | Multi-Round Continuity | Single Source of Numbers | Validation |
| :--- | :--- | :--- | :--- |
| One-off LLM report | Lost across chat sessions | Numbers drift in prose | None |
| Unstructured notes | Hard to recover current stance | Conflicting figures scattered | Manual |
| **Progressive Investment Research** | Human-recoverable `Current Model` + `update-log.md` | Canonical `row_id` signal registry + `models/` | Automated `scripts/validate_dossier.py` |

### FAQ

- **What kinds of research fit this dossier protocol?** Ongoing public equity coverage, deep-tech sector tracking, and multi-round thesis maintenance where new filings or channel checks arrive over months.
- **Does it require paid APIs or external databases?** No — everything is stored in plain-text Markdown files with zero-dependency Python scaffolding and validation scripts.
- **Which agents are supported?** Compatible with Claude Code, OpenAI Codex, Antigravity, Cursor, and any `SKILL.md` host.

---

Part of [investment-ai-lab](https://github.com/AlphaMao1/investment-ai-lab) · More projects at [github.com/AlphaMao1](https://github.com/AlphaMao1) · Released under the [MIT License](LICENSE).
