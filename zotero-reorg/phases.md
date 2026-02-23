# Phases

A summary of each phase in the Zotero reorganization: what it did, what it produced, and what went wrong. For the actual prompts used at each session, see [prompts.md](prompts.md).

## Backstory — The Failed First Attempt

The project started with direct SQLite writes to `zotero.sqlite`. This failed silently — Zotero maintains an in-memory cache that overwrites raw SQL changes on the next save. The Zotero dev team explicitly warns the SQLite database is an "internal database that has the benefit of being externally readable."

The pivot to a hybrid approach (read from SQLite, write via JS API) informed the entire architecture. A comprehensive reorganization plan was written upfront to avoid repeating the wasted context from the first attempt.

## Session 1 — Deep Analysis of Library Structure

*A single Python script extracts everything from SQLite + PDFs, saving all outputs to files. Claude Code writes the script, the script runs autonomously.*

**Key design decision:** Claude Code's job is to WRITE scripts, not to DO work interactively. A ~2,000-item library would exhaust the context window if processed interactively. Every heavy-lifting task runs as an autonomous Python script.

### 1.1 — SQLite Analysis + PDF Text Extraction

- Extracted `items_master.json` (all items with titles, DOIs, abstracts, tags, collections, creators)
- Extracted `library_structure.json` (collection/subcollection hierarchy)
- Generated `tag_analysis.md`, `doi_coverage.md`, `collection_diagnostics.md`
- Used pymupdf to extract text from PDFs lacking abstracts → `extracted_texts.json`

### 1.2 — Review Outputs

- Spot-checked extraction quality, DOI coverage, orphaned items, collection health
- DOI coverage stats determined how much could be enriched from OpenAlex vs. needing LLM

## Session 2 — External Tag Enrichment (OpenAlex + Semantic Scholar)

*Batch-query academic databases to get professionally curated subject classifications for items with DOIs. Free APIs, high-quality structured data.*

### 2.1 — OpenAlex Batch Lookup

- Batch-queried OpenAlex by DOI; extracted primary topic, keywords with relevance scores
- Saved to `openalex_enrichment.json` with checkpoint/resume support
- Required a free API key (rate limits are unusable without one)

### 2.2 — Semantic Scholar Fallback

- For DOIs not found in OpenAlex, queried Semantic Scholar (strict rate limit)
- Extracted fields of study + TLDR summaries
- Merged results into the enrichment file with source tracking

**Output:** `openalex_enrichment.json`, `external_enrichment_summary.md` (top topics/keywords across library)

## Session 3 — Taxonomy Design & LLM Classification

*Design a tag taxonomy (human task), then use Claude Haiku via the Anthropic API to classify all items against it. Three-layer enrichment strategy: collection rules → OpenAlex topics → LLM classification.*

### 3.0 — Taxonomy Design (Human Task)

*Not a Claude Code session. A taxonomy design step informed by the data from Sessions 1-2.*

- Inputs: collection names, top 50 existing tags, OpenAlex topic/keyword distributions
- Decided on tag format: `category/tag_name` (lowercase, underscores, Obsidian-compatible)
- ~70 tags across 6 categories: `topic/` (29), `method/` (10), `theory/` (10), `type/` (8), `population/` (8), `status/` (5 — user-managed, never LLM-assigned)

  Example: `topic/parenting`, `method/qualitative`, `theory/developmental_niche`, `type/empirical`, `population/roma`

- Also defined mapping rules: `old_tag_mapping` (e.g., `"Ρομά"` → `population/roma`) and `collection_tag_rules` (e.g., items in "Roma International" → `topic/roma_international` + `population/roma`)
- Every downstream step depends on the taxonomy — getting this right before proceeding is critical

### 3.1 — LLM Classification

*Classify all items against the taxonomy using Claude Haiku API (~$5-6 total including retries and recovery).*

The system prompt constrained the model to select 3-8 tags from the taxonomy, enforced category coverage rules (always at least one `type/` and `topic/`), and required JSON-only output. See the full prompt in [prompts.md — Prompt 3.1](prompts.md#prompt-31--generate-classification-script-new-session).

Each item's user prompt included the title, abstract (or PDF text as fallback), OpenAlex data if available, collection memberships, and the full taxonomy. Items with none of these signals were routed to manual review.

### 3.2 — Execute and Monitor

~90% classified successfully; the rest routed to manual review. A bug (reading only the first content block from multi-block API responses) was fixed mid-run.

### 3.2b — Recovery Pass

A recovery pass with improved parsing fixed a few dozen items; most remaining failures were genuinely out-of-domain — the LLM correctly refused to classify them.

### 3.3 — Merge into Final Plan

*Combine all tag sources into `final_tag_plan.json` — the authoritative plan for all downstream steps.*

- Three sources merged per item: collection-based rules, LLM classifications, mapped existing tags
- All items merged into a single authoritative plan
- Deduplicated tags, determined which old tags to remove vs. keep

## Session 4 — Collection Improvement Planning

*Use enriched tag data + collection diagnostics to propose structural improvements for human review.*

### 4.1 — Generate Proposals

- Python script analysed 5 categories: orphan placement, oversized splitting, tiny merging, taxonomy alignment, hierarchy flattening
- ~30 proposals generated with confidence levels and rationale

### 4.2 — Human Review & Approval

- Every proposal reviewed manually before approval
- Most approved after manual review; a few rejected or deferred
- Output: `approved_collection_changes.json` — ~60 collection operations

## Session 5 — Script Generation + Validation

*Convert the tag plan + approved collection changes into executable Zotero console scripts.*

### 5.1 — Generate Batch Scripts

- Python script generated ~30 files: collection batches, tag batches, plus test/smoke/validation scripts and a README
- Execution order enforced: collection scripts (Set A) before tag scripts (Set B)
- Every script includes DRY_RUN mode, error handling, and a summary return
- Key learning: Zotero 7 console wraps code in implicit async — use bare `await`/`return`, not IIFEs

Each tag batch script embeds ~200 item operations as a JSON data array, then applies them in a single transaction:

```javascript
var DRY_RUN = false;
var libID = Zotero.Libraries.userLibraryID;
var data = [
  {"key": "225FKZED", "remove": [], "add": ["topic/cultural_models", "type/empirical"]},
  // ... ~200 items per file
];
var ok = 0;
await Zotero.DB.executeTransaction(async function () {
  for (var i = 0; i < data.length; i++) {
    var d = data[i], item = await Zotero.Items.getByLibraryAndKeyAsync(libID, d.key);
    if (!item || DRY_RUN) continue;
    d.remove.forEach(t => item.removeTag(t));
    d.add.forEach(t => item.addTag(t, 0));
    await item.save();
    ok++;
  }
});
return "Batch: " + ok + "/" + data.length;
```

### 5.2 — Validation Script

- `validate_changes.py` compares DB state against both tag plan and collection changes
- `99_spot_check.js` for quick console-based sanity checks

## Session 6 — Execution & Validation

*Run all scripts on a copy of the Zotero data directory, validate, prepare handoff.*

### 6.1 — Test Run

To run scripts safely without touching the live library:

1. Copy the entire Zotero data directory (the folder containing `zotero.sqlite` + `storage/`)
2. In Zotero: `Settings → Advanced → Files and Folders → Data Directory Location` → point to the copy
3. Restart Zotero — it loads the copy as if it were the real library
4. Disable auto-sync (`Settings → Sync`) to prevent the copy from syncing to the cloud
5. Run scripts in `Tools → Developer → Run JavaScript`

### 6.2 — Debug and Complete Execution

Results:
- All JS scripts executed successfully in the Zotero console
- 55 collections created (5 required a [workaround for invalid parent keys](lessons.md#zotero-7-console-run-javascript))
- All collection and tag operations completed
- Post-validation: 100% match across tags, collections, and assignments

### 6.3 — Rescue Pass (Separate Session)

*Re-classify the manual-review items with a targeted prompt. This ran as a new Claude Code session — the execution/validation context from 6.1 was no longer needed.*

- ~60% fully resolved, ~40% partial, a handful of junk items
- 89 items remain for genuine manual review

## Session 7 (Optional) — Obsidian Template Setup

### 7.1 — Obsidian Integration

Configured Obsidian's Zotero Integration plugin to import the new tags as YAML frontmatter, using the `category/tag_name` format as native Obsidian nested tags. Added Dataview queries for browsing by topic, method, etc.
