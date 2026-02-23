# Prompts

The actual prompts given to Claude Code at each session. Privacy-edited (paths and names replaced with placeholders) and, where noted, trimmed — domain-specific details replaced with `[...]` annotations to keep the structural patterns visible.

For context on what each session produced and what went wrong, see [phases.md](phases.md).

---

## Session 1 — Deep Analysis of Library Structure

### Prompt 1.1 — Initial analysis `[NEW SESSION]`

```
I need you to analyze a Zotero library database and extract text from its PDFs.

The Zotero data directory is at: ~/zotero-reorg/data/
The SQLite database is at: ~/zotero-reorg/data/zotero.sqlite
PDFs are in two locations:
  - Imported: ~/zotero-reorg/data/storage/[8-CHAR-KEY]/*.pdf
  - Linked: ~/zotero-reorg/data/*.pdf (root level)

[DOMAIN-SPECIFIC NOTES: how to resolve linked vs imported PDF paths,
 handling linkMode=2 (absolute) and linkMode=3 (relative) attachments]

IMPORTANT: The SQLite database is READ-ONLY. Do not write to it under any circumstances.
IMPORTANT: Only analyze items in the user's personal library (libraryID=1).

IMPORTANT: Write a single comprehensive Python script that does ALL of the following
autonomously, then run it. Do NOT try to do this interactively — the library is too
large. The script should save all outputs to ~/zotero-reorg/outputs/ and print only
a brief summary to the console.

The script should:

1. Connect to zotero.sqlite and extract:

a) library_structure.json — Complete collection/subcollection hierarchy as nested JSON.

b) items_master.json — For every non-deleted, non-attachment, non-note item:
   itemID, key, type, title, DOI, abstract, tags, collections, creators, attachment paths
   [DOMAIN-SPECIFIC SCHEMA DETAILS: field name mappings, tag type codes]

c) tag_analysis.md — Total items/tags, top 50 by frequency, singleton tags,
   near-duplicates, items with zero tags

d) doi_coverage.md — DOI and abstract coverage stats

e) collection_diagnostics.md — Structure health: empty/tiny/oversized collections,
   orphaned items (with their tags and DOIs for later placement), nesting depth,
   near-duplicate names, multi-collection items

2. For every item with a PDF but no abstract, extract text using pymupdf.
   Save to extracted_texts.json. Skip items that already have abstracts.

Save all files to ~/zotero-reorg/outputs/. Print a brief summary at the end.
```

### Prompt 1.2 — Review outputs `[SAME SESSION]`

```
The script has finished. Please:

1. Read the brief summary it printed.
2. Open tag_analysis.md and show me the key findings.
3. Open doi_coverage.md and show me the coverage stats.
4. Open collection_diagnostics.md and show me:
   - How many orphaned items are there?
   - Which collections are very small (≤3 items) or very large (50+ items)?
   - Any near-duplicate collection names?
   - Maximum collection nesting depth?
5. From extracted_texts.json, tell me: how many PDFs were successfully extracted?
   How many failed? Show me 3 sample extractions so I can check quality.
6. How many items have NONE of: tags, DOI, abstract, or extractable PDF?
   These are the items that will need manual review.

Do NOT load the full JSON files into context — just read the summary stats and
show me targeted samples.
```

---

## Session 2 — External Tag Enrichment

### Prompt 2.1 — OpenAlex batch lookup `[NEW SESSION]`

```
I need you to enrich my Zotero library items with subject tags from the OpenAlex
academic database.

Write a Python script that does ALL of the following autonomously, then run it.

Input: ~/zotero-reorg/outputs/items_master.json
Output: ~/zotero-reorg/outputs/openalex_enrichment.json and
        ~/zotero-reorg/outputs/external_enrichment_summary.md

The script should:

1. Load items_master.json and collect all items with DOIs.
   [API-SPECIFIC DETAILS: DOI format normalization between OpenAlex URLs
    and Zotero's bare DOI format]

2. Batch-query OpenAlex (up to 50 DOIs per request):
   - Use the works endpoint with pipe-delimited DOI filter
   - Include mailto for polite pool + API key for rate limits
   - 0.5s delay between requests; retry on 429 with exponential backoff

3. For each matched work, extract primary topic (with hierarchy),
   top 3 topics with scores, top 5 keywords with scores.

4. Save results to openalex_enrichment.json keyed by item_key.

5. Produce external_enrichment_summary.md with coverage stats and
   top 20 topics / top 30 keywords across the library.

6. Log progress every 50 DOIs. Checkpoint every batch for resumability.
```

### Prompt 2.2 — Semantic Scholar fallback `[SAME SESSION]`

```
Now write and run a second Python script for items that OpenAlex missed.

Read openalex_enrichment.json and find items where match_found is false.
For each, query Semantic Scholar:
- Endpoint: https://api.semanticscholar.org/graph/v1/paper/DOI:{doi}?fields=s2FieldsOfStudy,tldr,title
- Rate limit: 1 request per second (MUST add 1-second delay between requests)
- Retry on errors with backoff

Merge results into openalex_enrichment.json (add "source": "openalex" or
"semantic_scholar" field). Update external_enrichment_summary.md with combined stats.
```

---

## Session 3 — Taxonomy Design & LLM Classification

### Prompt 3.0 — Taxonomy design `[HUMAN TASK, not Claude Code]`

This step happens in a regular Claude conversation (not Claude Code), or in person:

```
I'm designing a tag taxonomy for a Zotero library focused on [YOUR RESEARCH DOMAIN].
The library will be linked to Obsidian.

Here are the current collection names: [paste from library_structure.json]
Here are the top 50 existing tags: [paste from tag_analysis.md]
Here are the most common OpenAlex topics: [paste from external_enrichment_summary.md]
Here are the most common OpenAlex keywords: [paste from external_enrichment_summary.md]

The tags need to follow these format rules for Obsidian compatibility:
- Lowercase, no spaces
- Hierarchical using forward slashes: topic/child_development
- Categories: topic/, method/, theory/, status/, type/, population/

Please propose a complete tag taxonomy with all specific tags organized by category.
Aim for 50-100 total tags — enough to be useful, not so many that it becomes unwieldy.

Also propose mapping rules: which existing tags map to which new tags?
Which collection memberships should auto-assign which tags?
```

Save the agreed taxonomy as `tag_taxonomy.json`:

```json
{
  "categories": {
    "topic": ["child_development", "..."],
    "method": ["qualitative", "quantitative", "..."],
    "theory": ["..."],
    "type": ["empirical", "review", "..."],
    "population": ["..."],
    "status": ["unread", "read", "..."]
  },
  "old_tag_mapping": {"old tag name": ["new/tag1", "new/tag2"], "...": []},
  "collection_tag_rules": {"Collection Name": ["topic/relevant_topic", "population/relevant"], "...": []}
}
```

### Prompt 3.1 — Generate classification script `[NEW SESSION]`

```
I need you to create a Python script that classifies Zotero library items into a
tag taxonomy using the Anthropic API, then run it.

Input files (all in ~/zotero-reorg/outputs/):
- items_master.json — all items with titles, abstracts, current tags, collections
- openalex_enrichment.json — external subject tags from OpenAlex/Semantic Scholar
- extracted_texts.json — PDF text for items lacking abstracts
- tag_taxonomy.json — the finalized tag taxonomy (in ~/zotero-reorg/)

Output: ~/zotero-reorg/outputs/tag_assignments.json and classification_summary.md

The script should:

1. For each item, construct a classification prompt including:
   title, abstract (or PDF text fallback), OpenAlex data, collection memberships,
   and the full taxonomy as reference.

2. Call Claude Haiku via the Anthropic Python SDK to select the most appropriate tags.
   Use this system prompt:

   ---
   You are an academic librarian classifying research papers about child development,
   parenting, and Roma/immigrant communities into a controlled tag taxonomy.

   RULES:
   1. Select 3-8 tags from the taxonomy below. ONLY use tags that exist in it.
   2. Do NOT assign any status/ tags — those are user-managed.
   3. Always assign at least one type/ tag (empirical, review, theoretical, etc.).
   4. Always assign at least one topic/ tag.
   5. Assign method/ tags when the methodology is identifiable.
   6. Assign theory/ tags only when the paper explicitly uses or discusses that framework.
   7. Assign population/ tags based on who was studied or discussed.
   8. Respond with ONLY a JSON array of tag strings. No explanation, no markdown.

   Example response: ["topic/child_development", "method/qualitative", "type/empirical", "population/roma"]

   [Full taxonomy appended here — see schema in Prompt 3.0]
   ---

3. Process with:
   - Progress logging every 50 items
   - Error handling with retry (max 3 retries, exponential backoff)
   - Checkpoint saving every 100 items for resumability

4. Items without abstract, OpenAlex data, AND extractable PDF text →
   save to needs_manual_review.json rather than guessing.

5. Produce classification_summary.md with tag distribution statistics.

FIRST save the script and show me ONLY the classification prompt template for review.
Do NOT run until I approve.
```

### Prompt 3.2 — Execute and monitor `[SAME SESSION]`

```
The script looks good. Please run it now.

After it completes, show me:
1. How many items were classified successfully
2. The distribution of tags (which tags were assigned most/least often)
3. A random sample of 10 items with their assigned tags, so I can spot-check quality
4. How many items are in needs_manual_review.json
```

### Prompt 3.2b — Recovery pass `[SAME SESSION]`

```
The classification script has finished, but many items have warnings (missing type/
or method/ tags) or severe flags (fewer than 3 tags total).

Write and run a recovery script that:

1. Re-reads classify_checkpoint.json and tag_assignments.json
2. For items with warnings or severe flags, retry classification with:
   - Fixed parsing: concatenate ALL TextBlock content from the API response
   - Increased MAX_TOKENS: 512 instead of 256
3. Accept improved results only if they reduce warnings/severity
4. Do NOT re-attempt items in needs_manual_review.json
5. Save results back and produce classification_recovery_report.md
```

### Prompt 3.3 — Merge all tag sources `[SAME SESSION]`

```
Now write and run a Python script that creates the final unified tag plan by
merging all sources.

Inputs (all in ~/zotero-reorg/outputs/):
- items_master.json (collection memberships + existing tags)
- tag_assignments.json (LLM classifications)
- openalex_enrichment.json (external tags)
- ~/zotero-reorg/tag_taxonomy.json (mapping rules: old_tag_mapping + collection_tag_rules)

The script should:

1. For each item, combine tags from all sources:
   - Collection-based tags (from collection_tag_rules)
   - LLM classifications (from tag_assignments.json)
   - Mapped existing tags (from old_tag_mapping)
2. Deduplicate — if an item gets the same tag from multiple sources, keep once
3. Determine which existing tags to remove vs. keep

Save to ~/zotero-reorg/outputs/final_tag_plan.json and final_tag_plan_summary.md.
```

---

## Session 4 — Collection Improvement Planning

### Prompt 4.1 — Generate proposals `[NEW SESSION]`

**Prerequisites:** Sessions 1-3 complete. Depends on `library_structure.json`, `collection_diagnostics.md`, `items_master.json` (Session 1) and `final_tag_plan.json` (Session 3).

```
I need you to analyze a Zotero library's collection structure and propose
improvements based on both diagnostic data and enriched tag assignments.

Write a Python script that does ALL of the following autonomously, then run it.

Input files:
- library_structure.json, collection_diagnostics.md, items_master.json (from Session 1)
- final_tag_plan.json (from Session 3)
- tag_taxonomy.json (collection-tag mapping rules)
- zotero.sqlite (READ-ONLY, for collection IDs needed by JS scripts later)

Output: collection_improvement_proposal.json and .md (human-readable)

The script should analyze and propose improvements in 5 categories:

1. ORPHAN PLACEMENT — match unplaced items to collections via their enriched tags
2. OVERSIZED SPLITTING — cluster 50+ item collections by tag into subcategories
3. TINY MERGING — merge ≤3-item collections into siblings/parents where topics overlap
4. TAXONOMY-COLLECTION ALIGNMENT — identify tag categories without matching collections
5. HIERARCHY FLATTENING — eliminate unnecessary nesting depth

[CATEGORY-SPECIFIC PROPOSAL FORMAT for each: action, IDs, confidence, rationale]

The human-readable report should group by category, show item titles,
mark each proposal with [APPROVE] / [REJECT] checkboxes, and highlight
HIGH vs LOW confidence proposals.

IMPORTANT: Do NOT propose changes to collections that were recently reorganized
manually. If library_structure.json shows a clean, balanced subtree, leave it alone.
```

### Prompt 4.2 — Review and finalize `[SAME SESSION]`

```
Show me the collection_improvement_proposal.md report. I need to review each
proposed change before we generate scripts.

After I mark proposals as approved or rejected, create an updated file:
~/zotero-reorg/outputs/approved_collection_changes.json

This should contain ONLY the approved changes, ready for JS script generation
in Session 5. Format:
{
  "collections_to_create": [
    {"name": "...", "parent_id": N, "items_to_add": ["key1", "key2", ...]}
  ],
  "items_to_move": [
    {"item_key": "...", "add_to_collection_id": N, "remove_from_collection_id": N|null}
  ],
  "collections_to_rename": [
    {"collection_id": N, "old_name": "...", "new_name": "..."}
  ],
  "collections_to_delete": [
    {"collection_id": N, "name": "...", "prerequisite": "move items first"}
  ]
}
```

---

## Session 5 — Script Generation + Validation

### Prompt 5.1 — Generate batch scripts `[NEW SESSION]`

```
I need you to write a Python script that reads a tag assignment plan AND an
approved collection changes plan, then generates JavaScript files that run in
Zotero's built-in JS console (Tools → Developer → Run JavaScript).

Inputs:
- ~/zotero-reorg/outputs/final_tag_plan.json (tag changes)
- ~/zotero-reorg/outputs/approved_collection_changes.json (collection changes)
  NOTE: If missing, skip collection scripts and proceed with tag scripts only.
Output: ~/zotero-reorg/scripts/ (directory of .js files)

The Python script should generate TWO sets of numbered JS files:

=== SET A: COLLECTION SCRIPTS (run FIRST) ===
Test → create → move → rename → cleanup, each with DRY_RUN mode.
File naming: 00A_test, 01A_create, 02A_move_batch_NNN, 03A_rename, 04A_cleanup

=== SET B: TAG SCRIPTS (run SECOND) ===

Rules for each tag JS file:

1. BATCH SIZE: ~200 items per script
2. Each script must be SELF-CONTAINED — no dependencies on other scripts
3. Structure: embed item operations as JSON data array, remove old tags,
   add new tags (type 0), wrap in Zotero.DB.executeTransaction(),
   use item.save() inside the transaction
4. Use async variants (getByLibraryAndKeyAsync) inside transactions
5. Each script returns a summary string
6. Error handling — if one item fails, log and continue

File naming: 01B_apply_tags_batch_NNN.js, 00B_test_single_item.js,
99_spot_check.js (reads 10 random items, prints tag + collection state)

Run the Python script now to generate all the JS files.
```

### Prompt 5.2 — Generate validation script `[SAME SESSION]`

```
Now create two validation tools:

1. A PYTHON validation script (validate_changes.py) that reads both
   final_tag_plan.json and approved_collection_changes.json, then queries the
   (now-modified) zotero.sqlite to compare expected vs. actual state.
   Report tag matches/mismatches, collection creation/assignment status,
   orphan count, rename/delete status.

2. A small JS console script (99_spot_check.js) — picks 10 random items,
   prints their current tags and collection memberships for manual inspection.
```

---

## Session 6 — Execution & Validation

Session 6 is interactive — the prompts depend on what happens during execution.

### Prompt 6.1 — Test run `[NEW SESSION]`

```
I'm about to run the Zotero JS scripts we generated. I have:
- Pointed my Zotero to a copy of the data directory
- Disabled auto-sync
- Opened the JS console (Tools → Developer → Run JavaScript)
- Verified the library loaded correctly

STEP 1 — COLLECTION TEST:
I just ran 00A_test_collection_ops.js and here's the output:
[PASTE OUTPUT]

Does the collection creation/item-move/cleanup test look correct?

STEP 2 — TAG TEST:
I then ran 00B_test_single_item.js and here's the output:
[PASTE OUTPUT]

Does this look correct? Should I proceed with the batch scripts?
```

### Prompt 6.2 — Debug issues `[SAME SESSION, repeat as needed]`

```
I ran script [SCRIPT_NAME] and got this error:
[PASTE ERROR]

The script was supposed to process N items. It says it processed M before failing.

Can you:
1. Diagnose what went wrong
2. Generate a fix script that processes only the remaining items
3. Explain whether the already-processed items are safe (was the transaction committed?)
```

### Prompt 6.3 — Rescue pass for manual-review items `[NEW SESSION]`

A separate Claude Code session — the execution/validation context from 6.1–6.2 was no longer needed.

```
218 items were flagged for manual review during classification (needs_manual_review.json).
Most had no abstract, no DOI, and no extractable PDF text.

Write a Python script that re-attempts classification for these items using a more
aggressive strategy:
- Use title + any available metadata (even partial)
- Use collection membership as a stronger signal
- For items with only a title, allow the LLM to classify based on title alone
  (mark these as low-confidence)
- Use the same tag_taxonomy.json and Haiku API as before

For each item, output one of:
- "resolved": confident classification (3+ tags assigned)
- "partial": low-confidence classification (1-2 tags, flagged for review)
- "junk": item appears to be noise (meeting notes, admin records, etc.)
- "failed": genuinely unclassifiable

Update final_tag_plan.json with rescued items (mark source as "rescue_llm").
Generate a new JS script (01B_apply_rescued_tags.js) with DRY_RUN=true by default.
Produce a rescue_report.md with stats.
```

---

## Session 7 (Optional) — Obsidian Template Setup

### Prompt 7.1 — Obsidian integration `[NEW SESSION]`

```
I need help setting up an Obsidian template for the Zotero Integration plugin
that correctly imports our new tag structure.

Our tags use this format:
- Hierarchical with forward slashes: topic/child_development, method/qualitative
- All lowercase, underscores for spaces

The template needs to:
1. Pull tags from Zotero and format them as Obsidian YAML frontmatter properties
2. Include a clickable link back to the Zotero entry
3. Include title, authors, year, journal, abstract
4. Format annotation colors if available

Please generate:
a) A Nunjucks template file for the Zotero Integration plugin
b) A sample Dataview query that finds all notes tagged with a specific topic
c) A sample Dataview query that creates a table of all entries by method type
```
