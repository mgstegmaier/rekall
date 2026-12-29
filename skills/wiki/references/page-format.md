# Page format and property commands

## Page body

Every wiki page (except index.md and log.md):

```markdown
# Page Title

**Summary**: One to two sentences describing what this page covers.

**Sources**: [[source-1]], [[source-2]]

**Last updated**: YYYY-MM-DD

---

Main content. Link related concepts with [[wiki-links]].
Every factual claim references its source: claim text (source: filename).
A source outside the vault says so: claim text (source: filename, repo: UCG.DataEngineering.dbtCloud).

> **Contradiction**: Source A says X, but Source B says Y. [needs resolution]

A claim with no source: claim text [unverified]

## Related pages

- [[related-concept-1]]
```

## Properties

wiki/CLAUDE.md "Page frontmatter" lists the required and optional properties. CLI mechanics, after creating a page:

```bash
obsidian property:set vault="__VAULT_NAME__" path="wiki/pages/concept/llm-wiki-pattern.md" name="type" value="concept" type=text
obsidian property:set vault="__VAULT_NAME__" path="wiki/pages/concept/llm-wiki-pattern.md" name="date" value="2026-04-14" type=date
obsidian property:set vault="__VAULT_NAME__" path="wiki/pages/concept/llm-wiki-pattern.md" name="tags" value="knowledge-management,ai,patterns" type=list
obsidian property:set vault="__VAULT_NAME__" path="wiki/pages/concept/llm-wiki-pattern.md" name="sources" value="karpathy-llm-wiki.md" type=list
```

## Naming

wiki/CLAUDE.md "Placement" owns the rules (lowercase, hyphens, max 50 chars, unique basenames). Entity pages use the entity name (`andrej-karpathy.md`); summary pages include a source reference (`karpathy-llm-wiki-summary.md`).
