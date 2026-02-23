# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A collection of real-world plans for complex, multi-session Claude Code projects. No executable code — only documentation (Markdown) capturing phases, artifacts, and lessons learned from ambitious AI-assisted tasks.

## Plan Structure Convention

Each plan lives in its own directory with five standard files:

| File | Purpose |
|------|---------|
| `README.md` | Project overview: problem, approach, key numbers, tools used |
| `phases.md` | Session-by-session narrative: what was done, what was produced, what went wrong |
| `prompts.md` | The actual prompts given to Claude Code at each session (sanitized) |
| `artifacts.md` | Index of files produced at each phase (the plan doesn't include the actual artifacts) |
| `lessons.md` | Debugging insights, gotchas, and reusable patterns |

Each plan's README should start with a back-link: `> Part of [claude-code-plans](../README.md).`

## Adding a New Plan

1. Create a directory named with kebab-case (e.g., `zotero-reorg/`).
2. Scaffold all five files from the table above.
3. Add an entry to the plans table in the root `README.md` (plan name, domain, phase count, one-line summary).

## Writing Guidelines

- Plans document what actually happened, not idealized workflows. Include failures and pivots.
- Each phase should state its objective, outputs, and any gotchas encountered.
- Lessons should be specific and actionable — not generic advice. "Zotero's key charset excludes 0, 1, O" is good. "Always test your code" is not.
- Keep artifacts.md as a flat table per session — artifact name + one-line description.
- Reference tools and APIs by name with version/date context where relevant (APIs change).

## License

CC-BY-4.0 — note this when reusing content.
