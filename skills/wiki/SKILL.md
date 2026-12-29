---
name: wiki
description: LLM Wiki skill - ingest sources, query knowledge, lint for health (automated nightly). Maintains a persistent, interlinked wiki in the Obsidian vault from user-curated source documents. Based on Karpathy's LLM Wiki pattern.
---

# LLM Wiki Skill

A persistent, interlinked knowledge base in the Obsidian vault (Karpathy's LLM Wiki pattern). Each source enriches entity pages, concept pages, and cross-references. Claude does the bookkeeping; Mike curates sources and asks questions.

**Vault path:** `__VAULT__/`

Invoke with `/wiki`, `/wiki ingest`, `/wiki query`, `/wiki lint`, or when Mike says "add to wiki", "wiki this", "ingest this", "what does the wiki say about...", "check the wiki", "wiki health", "lint the wiki".

## Layers

1. Sources: `wiki/raw/` (Mike adds and removes files himself; Claude never modifies it) and `wiki/meetings/` (one note per meeting, written by the Fathom pipeline, then immutable).
2. `wiki/pages/<type>/<slug>.md`: Claude-maintained pages. The folder name is the page's `type`.
3. Schema: **`wiki/CLAUDE.md` in the vault owns structure** (layout, placement, page format, frontmatter, hard rules) and loads for any session touching wiki files. This skill owns the workflows. Layout follows Google's Open Knowledge Format idiom (`docs/research/2026-08-22-okf-for-obsidian-wiki.md`); only `type` frontmatter is required.

Research memos (`type: research`, `wiki/pages/research/`) are compiled pages that are also swept; see Mode: Research ingest.

The Fathom pipeline (`docs/plans/2026-08-21-wiki-revival-fathom-pipeline.md`) runs unattended: it writes meeting notes, ingests them and `wiki/raw/` files, and logs everything. It has standing permission to create and update pages anywhere in `wiki/`, including `index.md` and `log.md`. Review happens afterward, from pages and `wiki/log.md`.

If `wiki/index.md` or `wiki/log.md` is missing, read `references/bootstrap.md`.

## Mode: Ingest

Runs for a new meeting note or `wiki/raw/` file, or when asked. Ingest writes directly, with citations; the log is the audit trail. There is no discuss-before-writing step (that ceremony starved the wiki: five ingests in April 2026, then four months of silence).

1. Read the source: `obsidian read vault="__VAULT_NAME__" path="wiki/raw/{filename}"` (Read tool for PDFs and images; meeting notes are in `wiki/meetings/`).
2. Find existing pages by grepping `wiki/index.md` or `wiki/pages/` (recursively), or `obsidian search vault="__VAULT_NAME__" query="{concept}"`. Never Read `wiki/index.md` whole. Update existing pages rather than creating duplicates.
3. Create or update pages:
   - System: named platforms, services, or tools other things run on or call (vendor SaaS, an internal application, a homelab host).
   - Pipeline: scheduled or event-driven data flows with a source and a destination.
   - Person (`type: person`): for a meeting note, go through its `attendees` frontmatter. Every attendee the note shows making a decision, holding a stated role, or working on a project gets a page created or updated: a `### YYYY-MM-DD` entry at the top of `## Updates` naming the decision, role, or project (as a `[[wikilink]]`), citing the meeting note, the note added to `sources`, and `## State` rewritten if their role changed. Action items stay in the meeting note: nothing tracks whether one closed, so a person page never lists tasks anywhere. An action item can show which project someone works on; record the project, not the task. Name a new page with the attendee's display name slugified (`Jane Doe` -> `pages/person/jane-doe.md`, `title: "Jane Doe"`) so the graph's `attended` edges resolve. If the person already has a page under another slug, update it and add the display name to `aliases`. Skip attendees the note only lists, and skip the wiki owner.
   - Entity: places, organizations, tools, projects. Project pages capture current state, members, decisions, next steps.
   - Concept: ideas, patterns, methodologies, principles.
   - Summary: non-meeting sources only (long, raw, or external docs where the compiled summary is the artifact). Never create a per-meeting summary page: the meeting note is already Fathom's summary. Merge meeting content into entity, project, and concept pages citing the meeting note (Mike, 2026-08-25).
   - Prefer type `system` or `pipeline` over `entity` where they fit.
4. Set relation fields on `project`, `system`, and `pipeline` pages: `owner`, `people`, `maintainers`, `depends_on`, `part_of`, and for pipelines `runs_on`, `reads_from`, `writes_to`. Evidence from the source only; add to lists, never remove without a source (wiki/CLAUDE.md, "Page frontmatter").
5. Write `about` on the ingested source note (meeting note, session, or plan in the vault): the slugs you created or updated from it. Skip for `raw/` sources (read-only).
6. Cite every factual claim with `(source: filename)`. A source outside the vault names where it lives: `(source: filename, repo: <repo-name>)` for a git repo file, `(source: filename, external)` for anything else. An unmarked citation means a vault file.
7. Note contradictions explicitly, and mark claims from unreliable sources `[unverified]`.
8. Regenerate the index with `python3 ~/github_repos/personal_projects/rekall/scripts/wiki-index.py`. It is built from page frontmatter (a page's `description` is its index hook); never hand-edit entries.
9. Append to the END of `wiki/log.md`: `## [YYYY-MM-DD] ingest | {source-name}\n\nPages created/updated: [[page-1]], [[page-2]], ...`. Date it today, even when the source is older. The log is append-only run order; a backdated block mid-file breaks the ordering contract (lint check 7 catches it).

Page body layout, property commands, and slug conventions: `references/page-format.md`.

### Updating existing pages

Read the page, merge new information (never silently drop existing claims; note contradictions), write it with the Write tool (the CLI's `create` overwrites and loses properties), add the source to `sources`, set `date` to today, and append to `wiki/log.md`.

## Mode: Research ingest

Runs when the Fathom pipeline finds a new or edited memo in `wiki/pages/research/`, or when asked to sweep research. A memo is dated analysis that already lives in the wiki as its own page; this mode connects it to the pages it concerns and does nothing else.

**The whole write authority:** one line per memo under `## Research` on each page the memo concerns, plus the usual `wiki/log.md` entry.

Never, in this mode: create a page (a memo about something with no page is recorded in the log entry); rewrite `## State` (a memo is evidence, not a conclusion); add a `## Updates` entry; edit the memo; set `about` on the memo or add it to any page's `sources`.

1. Take `title`, `description`, `date`, `status`, `project:` and `tags:` from the memo's frontmatter.
2. Targets: the `project:` wikilink, plus each project, entity, concept, system, or person the findings are about, never one mentioned in passing. Grep `wiki/pages/` for names; a name with no page is skipped. More than four targets means you are matching mentions, not subjects.
3. Write the line under `## Research`, newest first. One line per memo per page; if the memo already has one there, rewrite it in place.
4. If the page lacks `## Research`, add it after `## Updates`, directly above `## Related pages` (or last, on a page with none).
5. Append one entry to the END of `wiki/log.md` naming the memo and every page touched.

Line shape:

```
- [[memo-basename]] (measured YYYY-MM-DD) — the question it asked. What the evidence showed. [open]
```

`measured` is the memo's own `date`. Status is `open` (default), `acted on`, or `superseded`. About 30 words: enough to decide whether to read the memo. Write findings, not recommendations: "Cortex returns no text coordinates at any flag" is a finding; "we should switch parsing engines" is a recommendation and never goes in a research line.

Example: `wiki/pages/research/bounding-boxes-doc-extraction.md` has `project: "[[doc-extraction]]"`, so `wiki/pages/project/doc-extraction.md` gets under `## Research`:

```
- [[bounding-boxes-doc-extraction]] (measured 2026-10-24) — would bounding boxes improve extraction? Page provenance covers 0.04% of field citations, and Cortex returns no coordinates at any flag. [open]
```

## Mode: Query

1. For cross-cutting questions, search first (`obsidian search vault="__VAULT_NAME__" query="{topic}"` or Grep over `wiki/`); the index's category grouping can miss pages.
2. Grep `wiki/index.md` or `wiki/pages/` for the names; never Read the index whole.
3. Read the relevant pages (`obsidian read`) and answer with citations to wiki pages and raw sources, e.g. `(wiki: [[llm-wiki-pattern]])`, `(source: karpathy-llm-wiki.md)`.
4. If the wiki doesn't cover it, say so and offer to add a source. If the answer is a valuable synthesis, offer to file it as a page.

## Mode: Plan

Files a plan or scope in `wiki/plans/` and links it from its project page. Only on request ("send this plan to Obsidian"); plans live in the repo's `docs/plans/` by default. Read `references/plan-mode.md` first.

## Mode: Lint

Automated nightly by launchd (`com.rekall.wiki-lint`), which notifies on regressions. Manually:

```bash
python3 ~/github_repos/personal_projects/rekall/scripts/wiki-lint.py --verbose
```

## Rules

wiki/CLAUDE.md "Hard rules" owns deletion, citations, index/log updates, contradictions, and wikilinks. Restated because it is easy to miss mid-workflow: never modify `wiki/raw/` or `wiki/meetings/`, both immutable source layers. The one exception is the lifecycle job (`wiki-cleanup.py`), which moves files marked `status: archive` to `wiki/archive/` and may rewrite wikilinks in both when unlinking a hand-deleted page. Never set `status: archive` yourself; `retired` is the writer's ceiling. `wiki/daily-notes-archive/` is `/today`-owned machinery: never ingest from it or write to it.

Keep pages focused (one concept or entity per page; split large ones). Related systems: `memory/` holds conversation continuity and point-in-time learnings (pages may `[[link]]` to it); `wiki/Ideas/` holds one note per idea from `/idea` (when one becomes work, promote it to a project page and mark the note `status: retired` with a pointer).
