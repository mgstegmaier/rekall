# Mode: Plan

Files a Claude Code plan or scope in the wiki so it is recall-indexed and linked from its project
page. Only on request ("send this plan to Obsidian", "file the plan in the wiki"): plans live in
the repo's `docs/plans/` by default (Mike, 2026-10-16).

**Where:** `wiki/plans/{YYYY-MM-DD}-{slug}.md`. Slug rules match pages (lowercase, hyphens, under 50
chars). Plans are not in `index.md`; the project page and recall are how they are found.

**Frontmatter** (all required except `about`):

```yaml
---
type: plan
date: 2026-09-07
status: draft            # draft | approved | complete | abandoned
project: "[[doc-extraction]]"
source: Claude Code plan-mode session 2026-09-07, UCG.DataEngineering.Snowflake
tags: [upland, plan]     # plus project tags
about: [page-slug, ...]  # optional -- see wiki/CLAUDE.md's relation fields
---
```

**How:**

1. Prepend the frontmatter to the plan file (`~/.claude/plans/*.md` or `docs/plans/*.md`) and write
   it to `wiki/plans/` with `obsidian create vault="__VAULT_NAME__" path="wiki/plans/{file}" content="..."`.
   If Obsidian is closed and the CLI fails, use the Write tool on the vault path.
2. Append to `wiki/log.md` at the END: `## YYYY-MM-DD` heading if today's is missing, then
   `**plan | {slug}**` and one line saying what the plan covers and its status.
3. Add one line under the project page's newest `## Updates` entry: `Plan: [[{slug}]] ({status}).`
   If the page has no update for today, add a dated `### YYYY-MM-DD` entry with that line.
4. When the status changes later, update the `status` property with `obsidian property:set`;
   never make a second copy.

**Format check** (Obsidian's renderer is stricter than a terminal): no inline code span may cross a
line break, SQL and commands go in fenced blocks, and no bare `<placeholder>` tokens outside
fences (they parse as HTML). Test: strip the fences; the backtick count must be even and no span
may contain a newline.
