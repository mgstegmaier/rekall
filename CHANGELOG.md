# Rekall changelog

The changes that affect an installed Rekall, newest first. Rekall has no version numbers, so each entry is dated and links the pull request or commit that made it.

To upgrade, run `git pull` and then `bash install.sh` in the rekall folder (see "Upgrading" in the README). An entry marked **Re-run install.sh** changes something the installer writes outside the repo, such as the Claude Code hooks, the Claude Desktop MCP entry, or the venv packages, so `git pull` alone doesn't pick it up.

## 2026-12-29

- The wiki skill's `SKILL.md` shrank from 321 to about 100 lines, so every ingest batch and every `/wiki` call loads less. The bootstrap commands, the Plan mode procedure, and the page-format and property reference moved into `skills/wiki/references/`, which `SKILL.md` names. Behavior is unchanged. **Delete `~/.claude/skills/wiki`, then re-run install.sh** to get the new copy.

## 2026-11-24

- New, optional, macOS only: a Wispr Flow meeting sweep, `scripts/wispr-sweep.py`. Run **`bash install.sh --with-wispr`** to schedule `com.rekall.wispr-sweep` weekdays at :45, 07:45 to 17:45. It reads meetings through the `wispr-flow` MCP server (add it at user scope and sign in first) with a headless Haiku call that has only the `search_meetings` and `get_meeting` tools, then works like the Granola sweep: a matching Fathom note gets one `## Wispr Flow notes` section, anything else becomes a new `source: wispr-flow` note. State is `wispr-state.json`; no Monday push. Flags: `--hours` (default 48), `--since`, `--dry-run`, `--no-wiki`.

## 2026-11-05

- The Fathom pipeline and the Granola sweep look back from their last clean run, not from now. Each run fetches from 26 hours (or `--hours`) before the last clean run, capped at 7 days. Before this, a fixed 26-hour window meant that a Granola note from a Friday meeting that ended after 3:30 PM, too late for Friday's last sweep, fell outside Monday morning's window and was never captured. `git pull` is enough.
- A failed Monday push is retried on the next run. The pipeline keeps the unsent to-dos in state (`monday_pending`) and marks each one as Monday creates it, so a retry doesn't create it twice. Meetings processed with Monday off, or by a `--since` backfill, are never pushed later.
- When a Granola sweep ingest batch fails, the sweep retries each note on its own, as the Fathom pipeline does. Before this, one bad note quarantined every note in its batch after two runs.

## 2026-11-03

- New, optional: read-only mirrors of your GitHub repos (phase 1 of the repo-search design). List repos under `[repos]` in `rekall.toml` and run **`bash install.sh --with-repos`** to schedule `com.rekall.repo-sync` at 07:00 and 13:00. Each mirror is a bare clone at `<data>/repos/<name>.git` holding every GitHub branch under `origin/*`, and the new `repo-mirrors` skill tells Claude to read current `main` from it with `git show`, `git grep` and `git log`. A failed repo logs `FAILED repo=<name> step=fetch` and the run exits 1; the recall hook adds a `Rekall repo sync:` line once a repo misses two runs in a row and one of them fell while you were working. `--uninstall` removes the schedule and leaves the mirrors. Without `[repos]` nothing changes. See "Read your GitHub repos" in the README.
- `scripts/wins-mine.py` reads your commits from the `[repos]` mirrors, on every pushed branch, instead of the clones under `[wins].repos_dir`. That key is no longer read, and the script prints a notice while it's still set; remove it from `rekall.toml`. Commits you never pushed, and repos not under `[repos]`, drop out of the evidence.
- The recall hook skips replies made only of acknowledgements, alone or combined, such as `great thanks` or `ok, go ahead`. It used to skip only a single one, so a combined reply searched the wiki and could inject context. `git pull` is enough.

## 2026-11-02

- **Re-run install.sh.** Re-runs now refresh the wiki skill and the `fathom-sync` command, unless you changed your copy. `install.sh` keeps a record of what it last wrote in the repo's gitignored `.installed/` folder, and prints `installed`, `updated` or `unchanged` for each copy. A copy you changed, a file it didn't write, or a symlink stays as it is, and the run names it with the `mv` command that installs the new version and the `diff` command that compares them.
- On this upgrade, copies placed by an older `install.sh` have no record, so each one prints `left as is: ... was not installed by rekall`. Run the printed `mv` once for each listed file, then re-run `install.sh`; later re-runs refresh it.
- `install.sh` refuses to take over another live clone's install. One machine runs one install, owned by the clone the recall hook in `~/.claude/settings.json` names. A run from a second clone or a git worktree, including `--uninstall` and `--standard`, stops before writing anything and prints the `--uninstall` command that moves the install.
- Logs follow `[data].state` in `rekall.toml`: the schedules, the launchers' log truncation, the recall hook's fallback log and the `fathom-sync` command all use the state folder instead of a fixed `~/.config/rekall`. The wiki skill's vault path and vault name come from `[vault].path`. After changing either setting, re-run `install.sh`.
- The venv packages are brought to the pins in `graph-memory/requirements.txt` on every run, so a venv someone upgraded by hand goes back to the pinned versions. If pip can't reach the network behind a corporate proxy, set up the CA bundle in SETUP.md and re-run.

## 2026-11-01

- The recall-use log (`recall-use.jsonl` in the digest log folder) now pairs each injection with the prompt that triggered it, found through the transcript's parent chain; it used to give each injection the next prompt. Each injection records its trigger kind (typed, queued or a harness message), graph-only injections are recorded with the documents they cited, and "read" and "reused" count only until the next prompt. Run `python3 graph-memory/digest/recall_use.py --rebuild` once to regenerate the existing log from transcripts; a copy of the old file is kept as `recall-use.v1-backup.jsonl`. `git pull` is enough otherwise.
- Index rebuilds are safe to interrupt. Each `build_index` and `build_graph` run is one SQLite transaction, so recall keeps the last good index during a full rebuild (it used to find nothing for up to 47 minutes), and a failed or killed rebuild leaves the index as it was instead of empty; the consistency check now runs before the commit. A change to `[index] embedding_model` re-embeds everything on the next run (it used to mix two models' vectors until a manual `--full`), a weekly full overdue by more than 7 days is retried every run, and a note with invalid UTF-8 is indexed instead of failing the run. `reindex.sh` logs `FAILED build_index rc=<n>` or `FAILED build_graph rc=<n>` and exits non-zero when a builder fails, and stops with `FAILED config` when the wiki folder is missing; a failed rebuild after a session digest is written to the digest log. No re-install or manual `--full` is needed: `git pull` is enough. ([#56](https://github.com/mgstegmaier/rekall/pull/56))
- The recall hook skips subagent hand-backs (user events starting "Another Claude session sent a message:") and "[Cross-session idle notice]" prompts, which it used to search and inject wiki context on. `git pull` is enough.
- `install.sh` skips a schedule that another LaunchAgent already runs (a hand-made plist under another label calling the same script) and prints how to move onto the `com.rekall.*` job, instead of loading a second copy that runs the job twice. `git pull` is enough.
- Two small recall and distil fixes. With the embedding model unavailable or mismatched, the recall hook and `search_wiki` now admit only strong keyword hits (a rare name or ID the prompt shares with a chunk) instead of every keyword hit, so a common-word prompt no longer injects stray chunks. `distil.py` strikes a note whose answer quotes something the note doesn't say in the same run, even when no other note succeeded, so a lone ungrounded note is quarantined after two runs; a failed call (non-zero exit, rate limit, outage) or an empty or unparseable answer still strikes only when another note in the run succeeded. `git pull` is enough.
- `graph-ingest.py --dry-run` is now dry. It lists the threads that match a project page and the pages they match (it does not apply the live run's skips for retired or unchanged threads), and makes no Claude call, takes no lock and writes no usage log or state; it used to call Haiku and append to the usage log. The settings page no longer loads fonts from Google Fonts, so it falls back to Arial and Georgia. README now lists every network destination. `git pull` is enough.
- The MCP tools are bounded. `read_page` returns at most 20,000 characters, starts with the path it read, takes an `offset` to continue, and accepts a vault-relative path (`wiki/pages/x.md`) so an ambiguous name can be resolved; it stays inside the vault. `search_wiki` caps its whole reply at 10,000 characters. The indexer no longer lets one long line or an overshooting line make a chunk past 1,600 characters; chunks of an existing index shrink as files change (or on a full rebuild). Pulling is enough; restart Claude Desktop.
- Recall readers survive a missing or mismatched index. They open `rag.db` read-only, so a search with no index no longer creates an empty file; the MCP `search_wiki` tool now says "No index yet: run graph-memory/reindex.sh." A model mismatch between the index and `[index] embedding_model` turns the meaning leg off (keyword hits only) instead of scoring stale vectors, and the hook never downloads a model: it loads the cached copy or fails. A failed text search no longer hides graph facts or the sign-in and sweep notices. One-word replies such as `go` or `thanks` return before the search imports load. `git pull` is enough.
- Recall output is capped as a whole. The 1,500-character budget now covers the header, every hit label, the "Wiki graph:" block and the sign-in and sweep notices, and the first hit and first graph fact are cut to fit instead of admitted whole (the graph block stays within 600). A hit's excerpt now picks the passage holding the most query terms anywhere in the section, not only around each term's first occurrence. The graph walk skips `mentions` edges while walking, so typed edges between neighbours reached only through wikilinks no longer fill the fact slots. `git pull` is enough.
- The index no longer holds meeting transcripts or distillates of them (the vault schema always said `meetings/transcripts/` is not indexed), and no longer doubles session rows when the distil step rebuilds with `--extra` pointing inside the corpus. The next hourly reindex after you pull removes existing transcript and duplicate rows; if it is interrupted nothing is half-applied, and the next run repeats it. `git pull` is enough.
- Session digests stay under their 40,000-character budget on every close. A session closed more than once used to send the transcript plus an already-recorded block that grew with each close (about 11,000 characters over by the sixth); the block is now capped at a quarter of the budget and the transcript fits what is left, including the new-since-last-write-up marker. `git pull` is enough.
- The hourly distil and every session digest now run `claude -p` lean (no MCP servers, no user settings, no saved session) and record tokens and cost per call in `digest/log/distil-usage.jsonl` under your data folder. `git pull` is enough.
- A staged session digest whose claude call fails three times, in runs where another digest succeeded (so not an outage, timeout or sign-in failure), is moved to `digest/pending/failed/` and no longer retried every hour; the text stays there, and moving it back to `pending/` retries it.
- Recall scores every keyword candidate against the 0.68 cosine floor instead of only the semantic top 10 (which silently dropped good hits ranked 11th or lower), and a rare name or ID now counts as a strong keyword hit only when the chunk body holds it, not just its title or file label. The keyword query is capped at the 12 rarest terms. No reinstall needed.
- Fathom pipeline capture. `wiki/raw/` is read recursively (hidden folders skipped) and each file is tracked by its path relative to `raw/`, so two `b.md` files in different folders both ingest; top-level files and research memos keep their existing state keys, so nothing re-ingests. Two meetings with the same title on one day get separate notes (`{date}-{slug}-{id6}.md`) instead of the second sharing the first's note. A research sweep that edits anything beyond added lines under `## Research` on the pages a memo names (or a `log.md` append) is logged and fails the batch, so the memo stays pending; the page is left as it is for you to review, not rolled back. The first today.md of a day no longer fails on Windows (`%-d`), and the settings page's Claude sign-in button shows the paste-a-token instruction there instead of raising. `git pull` is enough.
- Every scheduled job now runs under `run_prefix` with `PYTHONUTF8=1`. The hourly reindex (`graph-memory/reindex.sh`) and the nightly lint task skipped the prefix, so a Doppler-style prefix never reached the distil step, and the macOS lint task didn't set UTF-8 mode. Both now go through a launcher: reindex applies the prefix itself, and the new `scripts/run-wiki-lint.sh` runs the lint, then the archive lifecycle job on Sundays only (Windows used to run it nightly). **Re-run install.sh** so the lint LaunchAgent / scheduled task points at the new launcher.
- The install now checks the Claude sign-in. `install.sh` ends with one headless Claude call and prints a warning only when it fails; the setup page's Test button and `--reauth` use the same check, which now needs the reply `ok` as well as exit 0 (a signed-out CLI that printed "Not logged in" and exited 0 used to pass). SETUP.md gains the Sign in to Claude step it was missing, so a SETUP-path install stores `CLAUDE_CODE_OAUTH_TOKEN`. **Re-run install.sh** to get the check.
- The digest log now writes one outcome line per attempt: `digest ok`, `digest dropped <reason>` or `digest failed <exception>`, so the failure rate can be counted against attempts. No reinstall needed.
- The Fathom pipeline's ingest now reads the result line as JSON instead of searching for one compact string. An exit-0 result with `is_error` and sign-in wording (`OAuth session expired`, `Not logged in`) records the sign-in failure and stops the run, with or without an `error` field and however the JSON is spaced. A rate-limit or overload result with exit 0 counts as a failed batch but no longer deletes the sign-in failure marker; only a clean result clears it.
- Graph ingest stops re-recording facts a page already holds. The model now sees the page's newest `## Updates` bullets, not only `## State`, and a fact is skipped when its text matches an existing bullet, whatever the sender or date. Docs: the page-type list in `docs/vault-conventions.md` now matches what lint enforces, and the email and Teams citation form is documented.
- The recall hook no longer searches on prompts the harness wrote. Task notifications, cross-session messages, "Tool loaded.", session-continuation summaries, skill bodies and slash-command echoes used to get a full search and about 1,500 characters of context each, mostly noise. The hook now strips reminder blocks and returns before searching when nothing typed is left or the remainder starts with one of those markers; a question typed after a reminder block still gets recall. The session digest shares the same list (`graph-memory/harness_prompt.py`). `git pull` is enough.
- Re-running install.sh no longer adds a second recall hook. The installer matched a hook by the first command of each group, so when another tool's hook came first in the `UserPromptSubmit` group, the recall command wasn't recognised: every re-run appended another group and two `recall_hook.py` commands fired per prompt, and `--uninstall` left the original behind. It now matches every hook entry by script path, removes only the matching entries and drops a group only when it empties, so other tools' hooks are never touched. **Re-run install.sh**; if your `settings.json` already holds two recall commands, the re-run collapses them to one.

## 2026-10-27

- A skipped OS vault now says so. `find_secret` fell through to `.env` without a word when the `keyring` module was missing or its backend was broken, so a runner whose Python lacks `keyring` read secrets from a file that may not hold them and reported nothing. On 2026-10-26 that hid a stored `CLAUDE_CODE_OAUTH_TOKEN` from every scheduled job for most of a day: the jobs ran as though nobody had signed in. It now prints one line to stderr per process, naming the Python and the `pip install keyring` that fixes it.

## 2026-10-26

- The recall hook says when the meeting sweep has gone quiet. Until now a scheduler that stopped firing was invisible: the sign-in dialog only appears when a run actually reaches Claude and is refused, so a job that never starts says nothing at all and the wiki falls behind unannounced. The pipeline now records `last_success` in its state file on a clean finish, including a run with nothing to ingest, and the hook reports when three scheduled runs have been missed. It stays quiet unless you have also been at the keyboard for three scheduled runs, tracked in `hook-presence.json`, so an overnight sleep or a long weekend never warns before launchd's catch-up run has had its chance. Nothing latches: a successful sweep moves `last_success` forward and the line stops appearing on its own.
- New page type `research`: a dated memo that answers a question from evidence, says what the evidence does not support, and recommends nothing. Memos live in `wiki/pages/research/`, so they are indexed, linked, and in the graph like any other page, and `wiki-lint.py` and `wiki-index.py` know the type.
- The Fathom pipeline sweeps `wiki/pages/research/` on every run. For each new or edited memo it adds one dated line under a `## Research` section on the pages the memo's `project:` and `tags:` frontmatter names, creating that section when a page lacks one. The sweep creates no pages, rewrites no `## State`, and adds no `## Updates` entry, so an unattended run cannot change what a page says is true: a memo is dated evidence, and the conclusion drawn from it stays a human's to write. Turn the sweep off with `enabled = false` under `[research]` in `rekall.toml`. **Delete `~/.claude/skills/wiki`, then re-run install.sh** for the new ingest mode, and **copy the `## Research sections` block and the `type: research` line from `vault-template/wiki/CLAUDE.md`** into your own vault's `wiki/CLAUDE.md`.
  - No longer needed from the 2026-11-02 entry on; install.sh refreshes the skill.
- Ingest verification stops counting a source's own text. A source under `wiki/pages/` (a research memo) used to satisfy the post-ingest scan by containing its own basename, which verified nothing; the scan now excludes each source from the text it is checked against, so the check means some other page references it.
- An authentication failure no longer counts against the sources. The headless `claude -p` child can exit 0 on a refused call whose wording (`OAuth session expired and could not be refreshed`) matches none of the strings Rekall watches for, so three hourly runs blamed five healthy files and quarantined them. The pipeline now recognises that result, records it as an auth failure so the re-sign-in dialog fires, and stops the run instead of counting it. The final result line is also logged in full; the old 300-character cap hid the error behind a zero-token `<synthetic>` message.

## 2026-10-24

- The settings page has a **Sign in to Claude** button. It runs `claude setup-token`, which opens the Claude sign-in in your browser, and saves the token it prints to your system keychain as `CLAUDE_CODE_OAUTH_TOKEN`. The token never appears on the page or in a log. A **Test** button makes one background call the way the scheduled jobs do. If the sign-in can't capture the token, you can paste one from `claude setup-token` into the keys form. The Fathom pipeline, the reindex distiller, the session digest and the Graph ingest pass the stored token to `claude -p`, so they no longer depend on an interactive login. Without a stored token they use the CLI's own login, as before. `install.sh --standard` requires the sign-in before **Finish setup**.
- Rekall watches its Claude sign-in. When a background `claude -p` call is refused (`Not logged in`, an expired or invalid token), the job writes `~/.config/rekall/claude-auth-failed`. The next successful call deletes it. The settings page records when it saved the token in `~/.config/rekall/claude-token.json`, and the hourly pipeline treats a token 330 days old or older as close to expiry. In either case, a macOS dialog asks you to sign in again, at most once a day. Its **Sign in** button runs `scripts/setup-server.py --reauth`, which opens the Claude sign-in in your browser, saves the new token, tests it, and posts a notification. The recall hook also shows the problem in Claude Code and gives Claude the command, so you can ask Claude to sign you back in.
- On a new install, `install.sh --standard` starts the 30-day Fathom backfill in the background when it finishes. Progress goes to `~/.config/rekall/logs/backfill.log`, and closing Terminal doesn't stop it.

## 2026-10-23

- New installs on macOS can start from one Terminal command: `curl -fsSL https://raw.githubusercontent.com/mgstegmaier/rekall/main/bootstrap.sh | bash`. `bootstrap.sh` installs git (Apple's Command Line Tools), Python 3.13 (through uv, with no admin password), and the Claude Code CLI when they're missing. It clones the repo to `~/rekall/repo` and runs `install.sh --standard`, which writes `rekall.toml` with your macOS name and timezone. The installer then opens the settings page in your browser. You pick a vault there, either one Obsidian already has open or a new one at `~/rekall/vault`, and you save your Fathom key and work email. When you click **Finish setup**, the page closes itself and the installer carries on. The installer copies the vault template only into a vault that has no `wiki/` folder. Set `REKALL_VAULT=/path` to preset the vault. The settings page now takes the next free port up to 8095 when 8086 is in use. With the standard layout, the installer also links `~/Documents/rekall` to `~/rekall` so the folder shows up in Finder. It skips the link when anything already exists at that path, and `--uninstall` removes it only when it's still that link. When `bootstrap.sh` finds an existing install through its `com.rekall.wiki-reindex` agent, it updates that repo in place and never creates a second install. The example config now defaults to `~/rekall/vault` and `~/rekall/data` instead of `~/rekall-vault` and `~/rekall-data`. Existing installs keep the paths in their own `rekall.toml`, so nothing moves.
- On Windows, the scheduled tasks start bash through `conhost.exe --headless`, so no terminal window opens on each run. Before this change, every run of the reindex, Fathom pipeline, Granola sweep, and lint tasks opened a blank Git Bash window until it finished. Output still goes to `~/.config/rekall/logs/`. **Re-run install.sh** to re-register the tasks.

## 2026-10-22

- `vault-template/wiki/CLAUDE.md` now carries the relation fields (`owner`, `people`, `maintainers`, `depends_on`, `about`, `part_of`, `runs_on`, `reads_from`, `writes_to`, `attendees`), the `plan`, `note`, `decision` and `context` types, and the `sessions/`, `plans/` and `meetings/transcripts/` folders. The ingest agent reads this file on every run, so without it no relation fields get written. The template also gains the six Bases (`people`, `projects`, `entities`, `concepts`, `summaries`, `meetings`) the index header points to. Setup copies the template only once, so an existing vault keeps its old copy. **Copy `vault-template/wiki/CLAUDE.md` and `vault-template/wiki/*.base` into your vault's `wiki/` folder**, keeping any rules you added to your own `CLAUDE.md`.
- Meeting ingest creates or updates a person page for each attendee the note shows making a decision, holding a stated role, or working on a project, citing the meeting. Attendees who are only listed get no page. Action items stay in the meeting note and never appear on a person page, because nothing tracks whether they closed. Before this change, person pages were updated only when the agent happened to treat someone as a major entity, and a fresh vault got almost none. This costs extra ingest tokens per meeting. The rule lives in `skills/wiki/SKILL.md`, which the installer copies once and then skips. **Delete `~/.claude/skills/wiki`, then re-run install.sh** to get the new copy.
  - No longer needed from the 2026-11-02 entry on; install.sh refreshes the skill.
- `wiki-index.py` double-quotes an unquoted `title` or `description` that YAML would reject, such as `description: Sigma at Acme: Radar results`. One such line made Obsidian drop the page's whole frontmatter block and show it as body text. The index runs after every ingest, so this repairs pages already written.
- The scheduled jobs run Python in UTF-8 mode (`PYTHONUTF8=1`). On Windows, Python otherwise reads and writes files as cp1252, which garbles box-drawing characters and arrows and fails on characters cp1252 lacks.

## 2026-10-21

- Rekall hooks never block a prompt. Before this change, a missing `recall_hook.py` made Python exit 2, and Claude Code treats exit 2 from a `UserPromptSubmit` hook as a block, so every prompt was rejected. Both hook commands now check that the script exists first and exit 0 on any failure. When recall can't run, Claude Code shows `rekall unavailable: <reason>` and the reason is logged to `~/.config/rekall/logs/hook.log`. The installer replaces your old hook commands; it doesn't add the new ones beside them. **Re-run install.sh.** ([#16](https://github.com/mgstegmaier/rekall/pull/16))

## 2026-10-20

- Secrets are stored in the OS keychain by default, and the settings page opens at the end of install. **Re-run install.sh** (it adds `keyring` to the venv). ([#15](https://github.com/mgstegmaier/rekall/pull/15))

## 2026-10-19

- The Fathom pipeline skips the Monday push when `rekall.toml` has no `[monday]` board. ([#14](https://github.com/mgstegmaier/rekall/pull/14))

## 2026-10-18

- Wiki pages live in per-type folders, `pages/<type>/<slug>.md`. Scripts read `pages/` recursively, `wiki-lint.py` warns about a page outside its type folder, and `scripts/wiki-type-folders.py` moves misfiled pages. ([#13](https://github.com/mgstegmaier/rekall/pull/13))
- When two recall results score close together, recall prefers the more recent one. The first reindex after upgrading rebuilds the index once. ([#12](https://github.com/mgstegmaier/rekall/pull/12))

## 2026-10-16

- Microsoft Graph sign-in uses a device code on the settings page, so it needs no client secret. ([#11](https://github.com/mgstegmaier/rekall/pull/11))
- The Graph ingest skips Outlook meeting notices. ([#10](https://github.com/mgstegmaier/rekall/pull/10))
- Optional Microsoft Graph ingest: new facts and decisions from mail and Teams go onto the project pages a thread names. A local setup page configures it. ([#9](https://github.com/mgstegmaier/rekall/pull/9))

## 2026-10-07

- An MCP server gives Claude Desktop chat two wiki tools, `search_wiki` and `read_page`. **Re-run install.sh**, then restart Claude Desktop. ([`7f55d1b`](https://github.com/mgstegmaier/rekall/commit/7f55d1b), [#7](https://github.com/mgstegmaier/rekall/pull/7))
- The recall hook skips the canned prompts sent by the open-asks pane buttons. ([`334030a`](https://github.com/mgstegmaier/rekall/commit/334030a))

## 2026-09-24

- Cost audit: the session digest's auth is fixed, and recall, ingest, and reindex each do less work per run. ([`7190513`](https://github.com/mgstegmaier/rekall/commit/7190513))

## 2026-09-15

- Optional Granola sweep brings Granola notes into the wiki beside Fathom's. ([`0f29243`](https://github.com/mgstegmaier/rekall/commit/0f29243))

## 2026-09-13

- The wiki graph has typed edges (owns, maintains, depends_on, and others) from relation frontmatter. The recall hook leaves out plain `mentions` edges. ([`be95515`](https://github.com/mgstegmaier/rekall/commit/be95515), [`755e727`](https://github.com/mgstegmaier/rekall/commit/755e727))

## 2026-09-10

- Rekall installs on Windows. ([`7dcecc8`](https://github.com/mgstegmaier/rekall/commit/7dcecc8))

## 2026-09-05

- The index runs in WAL mode, so a reindex never blocks the recall hook. ([`3ad2cf5`](https://github.com/mgstegmaier/rekall/commit/3ad2cf5))

## 2026-09-04

- `install.sh` performs every setup step that writes outside the repo, and re-running it is safe. `bash install.sh --uninstall` reverses it. ([#1](https://github.com/mgstegmaier/rekall/pull/1))
- Wiki pages carry a lifecycle `status` (active, retired, archive). ([`76be8be`](https://github.com/mgstegmaier/rekall/commit/76be8be))

## 2026-09-03

- First public release.
