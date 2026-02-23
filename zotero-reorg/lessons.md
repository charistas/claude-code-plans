# Lessons Learned

Debugging insights and gotchas from the Zotero reorganization project.

## Zotero 7 Console (Run JavaScript)

- **Never write to `zotero.sqlite` directly** (e.g., via Python's `sqlite3` module or a DB browser). Zotero caches data in memory and will overwrite or ignore your changes. All writes must go through Zotero's JS API (`item.saveTx()`, `Zotero.DB.queryAsync()`, etc.) which keeps the cache consistent. Read-only SQLite access from outside Zotero is fine for analysis and validation. See [phases.md — Backstory](phases.md#backstory--the-failed-first-attempt) for how this was discovered the hard way.
- **Implicit async wrapper.** Zotero 7's "Run JavaScript" dialog wraps your code in an implicit `async function`. Use top-level `await` and `return` directly. Do NOT wrap in `(async () => { ... })()` — the console won't display the resolved Promise value (shows `undefined`).
- **`Zotero.debug()` is invisible.** Output from `Zotero.debug()` does NOT appear in the Error Console / Browser Console. Always use `return` for user-visible output.
- **Key charset matters.** Zotero's key format uses `23456789ABCDEFGHIJKLMNPQRSTUVWXYZ` — it excludes `0`, `1`, and `O`. Collections created outside Zotero (imports, direct DB edits) may have invalid keys. This causes `"key is not valid"` errors when setting `parentID`/`parentKey`. Workaround: create the collection without a parent, then set `parentCollectionID` via `Zotero.DB.queryAsync()`.

## SQLite Validation

- **Quit Zotero before validating.** The SQLite database is locked while Zotero is running. The validation script requires exclusive read access.

## OpenAlex & External Enrichment

- **OpenAlex is excellent for social sciences.** Coverage was high — most DOIs returned rich topic hierarchies and keywords.
- **Batch 50 DOIs per request.** OpenAlex supports pipe-delimited DOI filters in a single GET request. This is dramatically faster than one-at-a-time lookups.
- **API key is required.** Unauthenticated OpenAlex requests are capped at ~100 credits/day — unusable for batch work. A free API key bumps this to 100,000 credits/day.
- **Normalize DOI formats when matching.** OpenAlex returns DOIs as full URLs (`https://doi.org/10.xxx`); Zotero stores bare DOIs (`10.xxx`). Strip the prefix when matching.
- **Semantic Scholar as fallback works.** For DOIs not in OpenAlex, Semantic Scholar filled gaps — but its 1 req/sec rate limit makes it slow for large batches.
- **Mind what you send externally.** The pipeline sends DOIs and titles to OpenAlex/Semantic Scholar, and titles + abstracts + PDF excerpts to the Claude API. If your library contains sensitive material, check your institution's data-sharing policies first.

## LLM Classification

- **Always concatenate all content blocks.** The Claude API can return multiple `TextBlock` objects in a single response. Reading only `response.content[0].text` silently drops content and causes parse failures.
- **Be generous with `MAX_TOKENS`.** 256 tokens caused truncated JSON responses. 512 resolved it with no quality loss.
- **Not all failures are bugs.** Many items the LLM "failed" to classify were genuinely out-of-domain (PhD supervision records, AI/ML papers, literary theory). The correct response was to route them to manual review, not retry harder.

## Pipeline Design

- **Checkpoint early, checkpoint often.** The initial design used 100-item checkpoint intervals, but early failures showed this was too coarse. The final design saves after every item. A full library's worth of LLM calls will hit rate limits, network errors, and API hiccups. Resumability is not optional.
- **Separate propose → review → execute.** The AI proposes collection changes, the human reviews them, then the AI generates execution scripts. Skipping the review step for destructive operations is asking for trouble.
- **JSON as interchange format.** Every phase reads from and writes to JSON files. This makes the pipeline composable and debuggable — you can inspect and manually edit intermediate artifacts.
- **Batch generated scripts.** A full library's worth of tag operations in a single Zotero console script would time out. Batching into files of ~200 items each kept execution reliable.
- **Three-layer enrichment beats any single source.** Collection-based rules (free, instant) → OpenAlex topics (free API, high quality) → LLM classification (cheap, flexible). Each layer catches what the previous one missed.

## Context Window Management

- **Claude Code writes scripts, it doesn't do the work.** Processing a large library interactively in Claude's reasoning would exhaust the context quickly. Instead, Claude Code writes a Python script that runs autonomously — no context consumed during execution.
- **Use files as inter-session memory.** Every session produces JSON/MD output files. The next session loads only what it needs. `final_tag_plan.json` was the critical handoff artifact between sessions.
- **Keep sessions focused.** Each session had one clear objective. Mixing analysis and execution in the same session wastes context on data that's only needed for one task.
- **Ask for targeted samples, not full datasets.** Have scripts write to files. Ask Claude Code to show a few random items for spot-checking, never the full JSON.

## Cost

- **LLM classification cost ~$5-6** using Claude Haiku. The original estimate of $1-3 was optimistic — actual token usage (taxonomy in every prompt + retries + recovery passes) roughly doubled the projection. Still cheap for the time saved.
