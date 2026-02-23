# Claude Code Plans

Real-world examples of using [Claude Code](https://docs.anthropic.com/en/docs/claude-code) to run complex, multi-session projects.

Most AI coding demos are small and self-contained. These plans are the opposite — they document ambitious tasks that span multiple phases, involve iterative LLM passes, and require careful coordination between human decisions and AI execution.

## Why This Exists

When I started using Claude Code for non-trivial projects, I couldn't find examples of how other people structured large plans. The small demos didn't help. So I started saving mine.

Each plan here captures:

- **The phases** — how the task was broken into discrete, verifiable steps
- **The artifacts** — an index of files produced at each stage
- **The lessons** — what went wrong, what I'd do differently, and reusable patterns

## Plans

| Plan | Domain | Phases | Summary |
|------|--------|--------|---------|
| [Zotero Reorg](zotero-reorg/) | Python, JS, SQLite | 7 | Reorganize a ~2,000-item Zotero library: LLM classification, taxonomy design, collection restructuring, JS codegen for Zotero console |

## Patterns Worth Stealing

Patterns that emerged from this work and generalize well to AI-assisted projects:

- **Checkpoint everything.** Long-running LLM passes will fail partway through. Design for resumability from the start.
- **Validate after every generation step.** Never trust generated code without a verification pass. Build the validator as part of the same prompt.
- **Keep LLM outputs in structured JSON.** Downstream tooling (merge scripts, validators, code generators) needs machine-readable data, not prose.
- **Separate "propose" from "approve" from "execute."** Let the AI propose changes, review them yourself, then have the AI generate execution scripts. Never skip the human review step for destructive operations.
- **Accumulate lessons in a memory file.** Claude Code's auto-memory means hard-won debugging insights persist across sessions.

## Structure

```
claude-code-plans/
├── README.md
├── zotero-reorg/
│   ├── README.md          # project overview and outcome
│   ├── phases.md          # session-by-session summary
│   ├── prompts.md         # actual prompts used at each session
│   ├── artifacts.md       # index of files produced at each phase
│   └── lessons.md         # collected gotchas and debugging insights
├── another-project/       # (future case studies)
│   └── ...
```

## Contributing

If you have your own Claude Code plans worth sharing, open a PR. See the existing plans for the expected format.

## License

[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) — use, adapt, and share with attribution.
