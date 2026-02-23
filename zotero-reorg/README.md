> Part of [claude-code-plans](../README.md).

# Zotero Library Reorganization

Reorganize a ~2,000-item academic Zotero library using LLM-powered classification, a custom taxonomy, and generated JavaScript scripts for the Zotero 7 console.

## The Problem

A ~2,000-item Zotero library had grown organically over years — inconsistent tags, flat collection structure, many untagged items. Manual cleanup wasn't feasible.

## The Approach

A hybrid architecture: **read from SQLite** (fast, comprehensive analysis), **write via JS API** (safe, validated by Zotero's own engine). An earlier attempt using direct SQLite writes failed — Zotero's in-memory cache silently overwrites raw SQL changes.

Claude Code orchestrated a multi-phase pipeline across multiple sessions. Collection rules covered the majority of items; external enrichment and LLM classification handled the rest.

1. **Analyse** the library: SQLite extraction, PDF text extraction (pymupdf), collection diagnostics
2. **Enrich** items with external academic metadata from OpenAlex (batch DOI lookups) and Semantic Scholar (fallback)
3. **Design** a tag taxonomy collaboratively (human task, informed by data from steps 1-2)
4. **Classify** every item using a three-layer strategy: collection-based rules → OpenAlex topics → LLM classification (Claude Haiku via API)
5. **Merge** all tag sources into a unified plan, then propose collection structure improvements
6. **Generate** Zotero 7 console JavaScript to apply all changes (collections first, then tags)
7. **Validate** the result against the plan using direct SQLite reads, then execute on a test copy

## Key Numbers

| Metric | Value |
|--------|-------|
| Total items | ~2,000 |
| Avg tags per item (before → after) | 1.2 → 6.5 |
| Taxonomy tags | ~70 across 6 categories |
| Items classified by LLM | ~90% |
| Manual review remaining | ~4% |
| API cost (Claude Haiku) | ~$5-6 |

## Outcome

After execution, every item was assigned to at least one collection and tagged against the taxonomy. Post-validation confirmed all items matched the plan. A small percentage remain for manual review — mostly items with no abstract, no DOI, and no extractable PDF text. The LLM correctly refused to guess on these rather than hallucinating tags.

## Documentation

- [phases.md](phases.md) — summary of each phase with key outcomes and gotchas
- [prompts.md](prompts.md) — the actual prompts given to Claude Code at each session
- [artifacts.md](artifacts.md) — index of files produced at each phase
- [lessons.md](lessons.md) — debugging insights and Zotero-specific gotchas

## Tools Used

- **Claude Code** (Opus) — orchestration, script generation, validation across all sessions
- **Claude API** (Haiku, via Python) — bulk item classification
- **OpenAlex API** — external academic metadata enrichment (topics, keywords per DOI)
- **Semantic Scholar API** — fallback enrichment for DOIs not in OpenAlex
- **Python** — all pipeline scripts (extract, enrich, classify, merge, propose, generate, validate)
- **pymupdf** — PDF text extraction for items lacking abstracts
- **JavaScript** — Zotero 7 console scripts (generated, not hand-written)
- **SQLite** — read-only analysis and validation against Zotero's database
