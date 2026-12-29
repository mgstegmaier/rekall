# Bootstrap

Run on first invocation, when `wiki/index.md` or `wiki/log.md` is missing.

```bash
ls "__VAULT__/wiki/index.md" 2>/dev/null
mkdir -p "__VAULT__/wiki/raw"

obsidian create vault="__VAULT_NAME__" path="wiki/index.md" content="# Wiki Index\n\nContent catalog for the LLM-maintained wiki.\n\n---\n\n## Entities\n\n_No entity pages yet._\n\n## Concepts\n\n_No concept pages yet._\n\n## Summaries\n\n_No summary pages yet._"
obsidian property:set vault="__VAULT_NAME__" path="wiki/index.md" name="okf_version" value="0.2" type=text

obsidian create vault="__VAULT_NAME__" path="wiki/log.md" content="# Wiki Log\n\nChronological record of all wiki operations.\n\n---"
obsidian property:set vault="__VAULT_NAME__" path="wiki/log.md" name="type" value="log" type=text
obsidian property:set vault="__VAULT_NAME__" path="wiki/log.md" name="date" value="{YYYY-MM-DD}" type=date
obsidian property:set vault="__VAULT_NAME__" path="wiki/log.md" name="tags" value="wiki,log" type=list
```
