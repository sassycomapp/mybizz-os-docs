---
title: "daily-ops"
doc-id: "mb-2d7af6f7"
updated: "2026-12-31"
type: procedure
tags: ["documents", "PDLF"]
aliases: ["mb-2d7af6f7"]
---
# Daily Operations — Quick Reference

Your manual, in the order you need it. The reference documents hold the detail.

---

## 1. Start a session

### Start a Claude Code session

1. In the Claude desktop app, Code tab, open a new session in the workspace for the work: `/home/dev-p/claude-workspace/<workspace>`. What each workspace is for, and where it may write: [[[mybizz-os-docs:os-reference-docs/projects-config]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-config.md), "Workspaces".
2. First message: `/session-start <topic>`, where the topic is a project slug (`mb-1-fda`, `mb-2-subs`, `mb-3-cs`, `mb-4-ecom`, `mb-5-mgmt`) or a subject such as `pdlf`.
3. Check the reply: it must open with a GBrain part, then Read, State, Conflicts and Ready. A reply without the GBrain part has broken the routine; ask Claude to run it again.
4. A project's next work is in its project library's `planned-work` folder, one file per task. Tasks with no other home are in `C:\data-mybizz-mgt\desktop\Davids Management.xlsx`, sheet Random Tasks.

### The development plan: which stage, which workspace

The Mybizz applications are scoped and built in six stages, each complete before the next starts. The stages are defined only in [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md), section 3; read it there. Before opening a session, find the stage the work belongs to, then open its workspace:

| Stage | Workspace |
|---|---|
| 1. Scope and design the four products | The product's own: `Projects-FDA`, `Projects-Subs`, `Projects-CS`, `Projects-Ecom` |
| 2. Scope `mb-5-mgmt` | `Projects-Mgmt` |
| 3. Design the global features, their shared acceptance tests and the one schema | `Projects-Global` |
| 4. Build the four products | The product's own |
| 5. Standards audit | `Projects-Global` |
| 6. Adjust and build `mb-5-mgmt` | `Projects-Mgmt` |

### Start OpenCode

Only for work that Claude Code cannot do.

```bash
cd ~ && opencode web --hostname 0.0.0.0
```

```bash
pkill -f opencode; sleep 3; cd ~ && opencode web --hostname 0.0.0.0
```

### Open any project inside opencode webUI with

projects/data-mybizz-mgt

projects/mb-1-fda-app1

projects/mb-1-fda-project-library



projects/mb-2-subs-project-library

projects/mb-3-cs-app1
projects/mb-3-cs-app3
projects/mb-3-cs-project-library
projects/mb-4-ecom-app1
projects/mb-4-ecom-app3
projects/mb-4-ecom-project-library
projects/mb-archify-scope
projects/mb-close-out
projects/mb-compile-rules
projects/mb-form-builder
projects/mb-memory-system-diagnostic
projects/mb-project-docs
projects/mb-sentinel-review
projects/mb-submit-memory
projects/mb-sysdoc-creator
projects/mybizz-config-docs
projects/mybizz-os-docs
projects/pdlf
projects/project-library-global
projects/scripts

### STOP OPENCODE

```bash
pkill -f "opencode web"
```

Then run Start sequence above.

### OPENCODE CROSS-PROJECT FILE ACCESS — GRANT / REVOKE

```bash
mg-grant --path <folder> --count N
```

`<folder>`: WSL forward-slash form (`/mnt/c/...`) — required, not optional.
Windows backslash paths are consumed as escape characters and can never
match. `N`: writes to allow.
Reads open for 30 minutes, no count needed. Closes automatically at 30
minutes or when the write count hits zero, whichever's first.

```bash
mg-revoke --path <folder>
```

Check active grants: `cat ~/.config/cupcake/policies/opencode/cup-grants-data.rego`

Full mechanics: [[[mybizz-config-docs:cupcake/cupcake-reference|Usage, Invocation, and Worked Examples]]](C:/mybizz/mybizz-config-docs/cupcake/cupcake-reference.md), [[[mybizz-config-docs:cupcake/cupcake-config|Cupcake Configuration]]](C:/mybizz/mybizz-config-docs/cupcake/cupcake-config.md).

---

## 2. Finish a session

### Close out

Run `/mb-close-out`. It writes the session page, saves the facts, updates the project documents, asks for your approval once, and gives you one terminal block that ends with commit all. A second block appears only when a governed fact needs your promotion. Procedure: [[[mybizz-os-docs:operating-procedures/opening-and-closing]]](C:/mybizz/mybizz-os-docs/operating-procedures/opening-and-closing.md).

### Commit all, outside a close-out

Once, when a step is finished and checked. Never during a step.

```bash
bash /mnt/c/mybizz/scripts/commit-all.sh "what you did"
```

It commits every repository on the commit-all list, updates GBrain and pushes. The commit hook (`mb-doc-check`) runs inside every commit; never skip it with `--no-verify`. To see first what would be committed: `bash /mnt/c/mybizz/scripts/commit-all.sh --status`. Procedure: [[[mybizz-os-docs:operating-procedures/commit-all-repositories]]](C:/mybizz/mybizz-os-docs/operating-procedures/commit-all-repositories.md).

### New projects

David makes a new project's folders by hand, from the list of standard folders in [[[pdlf:app-factory/phase-b-discover-and-define/b11-config|Step 11 Configuration]]](C:/pdlf/app-factory/phase-b-discover-and-define/b11-config.md). PDLF's Step 11 checks them.

---

## Gbrain

### Gbrain sync issues (Tail current run)

```bash
tail -30 "$(ls -t /mnt/c/mybizz/logs/gbrain-logs/sync-*.log | head -1)"
```

### Gbrain sync issues (Tail the actual error)

```bash
grep -iE "error|fail|429|400|413|token|rate" "$(ls -t /mnt/c/mybizz/logs/gbrain-logs/sync-*.log | head -1)" | tail -15
```

### Run gbrain-sync.sh

```bash
dev-p@dev-p:~$ bash /mnt/c/mybizz/scripts/sync-gbrain.sh
```

### gbrain. Inspect why items were not synced

```bash
grep -h "Skipped .* candidate" $(ls -t /mnt/c/mybizz/logs/gbrain-logs/sync-*.log | head -8); git -C /mnt/c/mybizz/mybizz-os-docs status -s
```

## 3. Morning tasks

1. **At logon — runs by itself.** The task `MorningTasks` runs whatever is due: the OpenCode clean-up every day, and the weekly backup to Google Drive after 7 days. Wait until its window closes before opening WSL. How it works: [[[mybizz-os-docs:operating-procedures/morning-tasks-explainer]]](C:/mybizz/mybizz-os-docs/operating-procedures/morning-tasks-explainer.md).
2. **When its pop-up says the dream cycle is due — in Claude Code.** Run `/mb-memory-system-diagnostic`. At its end it asks whether to run the dream cycle: answer yes. If the pop-up reports that the backup failed, answer no until it has succeeded.

Configuration exams are in your Google Calendar task list, for when something drifts or changes.

---

## 4. Checks you can run

### GBRAIN HEALTH CHECK

```bash
gbrain doctor
```

Expected result since 2026-09-30: overall **30/100**, and the only FAIL is `cycle_freshness` (dream cycles have not run for most sources — by design). Scoring: minus 20 per FAIL, minus 5 per WARN. A different FAIL, or a lower score with new FAIL lines, needs attention. The baseline is saved as `~/backups/doctor-after-sync2.txt`.

Never upgrade GBrain with `gbrain self-upgrade` or `gbrain upgrade` — the procedure is in [[[mybizz-config-docs:gbrain/gbrain-reference|Reference: Commands, Mechanics, Incidents, Troubleshooting]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-reference.md) → Upgrading.

### GBRAIN TEST — confirm search is working

```bash
gbrain search "client instance architecture"
```

Should return results.

### CHECK WHAT'S NOT COMMITTED YET

```bash
bash /mnt/c/mybizz/scripts/commit-all.sh --status
```

Shows the uncommitted changes of the documentation repositories listed in [[[mybizz-os-docs:operating-procedures/commit-all-repositories]]](C:/mybizz/mybizz-os-docs/operating-procedures/commit-all-repositories.md) and changes nothing. `(nothing to commit)` means that repository is clean. Any lines printed mean uncommitted changes — see the `sync_freshness` fix in section 5 for why this matters.

### REBUILD THE DOCMAP

```bash
python3 /mnt/c/mybizz/scripts/build-docmap.py           # shows what would change, changes nothing
python3 /mnt/c/mybizz/scripts/build-docmap.py --write   # rewrites the folder trees of docmap.md
```

`/mb-close-out` runs this at every close-out and writes the new descriptions, so a hand run is needed only between close-outs. Only the folder trees are rebuilt. Existing descriptions are kept; new folders and files are added marked "(new — add a description)"; entries that no longer exist are removed. Commit the result with `commit-all.sh`.

### TEST mb-doc-check

```bash
bash /mnt/c/mybizz/mybizz-config-docs/gbrain/tests/run-tests.sh
```

It must end with `OK`. Run it after any change to `mb-doc-check.py`, and with `slug-selftest` after a GBrain upgrade.

### Tell the Agent to Search GBrain

Outside a project workspace, add this to the start of any prompt. In a project workspace only the Librarian searches.

```
Before starting, search GBrain for: [your topic here]
```

### OPENCODE — USEFUL KEYS

| Key           | What it does                |
| ------------- | --------------------------- |
| Tab           | Switch Plan / Build mode    |
| Ctrl+G        | Stop the agent mid-response |
| Ctrl+X then N | New session                 |

### Check documents with mb-doc-check

The hook runs it inside every commit, so day to day nothing is needed. To check one repository by hand:

```bash
python3 /mnt/c/mybizz/scripts/mb-doc-check.py check --root /mnt/c/mybizz/mybizz-os-docs
```

It must end with `all clear`. Replace the folder to check another repository. To confirm the hook's list of repositories matches GBrain: `python3 /mnt/c/mybizz/scripts/mb-doc-check.py sources-check`; it must say `everything matches`.

---

## 5. When something breaks

### Kill WSL:

1. In WSL: `systemctl --user stop memory-governor-api memory-governor-worker`
2. In WSL: `sudo pg_ctlcluster 16 main stop`
3. Confirm: `pg_lsclusters` shows the cluster `down`, and
   `systemctl --user is-active memory-governor-api memory-governor-worker`
   shows `inactive` for both.
4. In PowerShell: `wsl --shutdown`

`wsl --shutdown` stops Linux instantly; PostgreSQL then has to recover on
the next start — stopping the services first avoids that. Full procedure:
[[[mybizz-config-docs:postgresql/postgresql-reference|Reference: Commands, Procedures, and Troubleshooting]]](C:/mybizz/mybizz-config-docs/postgresql/postgresql-reference.md) → Clean shutdown.

### POSTGRESQL SURVIVING A WSL RESTART

Auto-starts with WSL (systemd, `postgresql.service`). If GBrain won't connect after a
restart, check this first:

```bash
pg_lsclusters
```

If `down`:

```bash
sudo pg_ctlcluster 16 main start
```

Details: [[[mybizz-config-docs:gbrain/gbrain-config|Configuration]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-config.md).

### FIX: `gbrain doctor` FAILS `sync_freshness` EVEN AFTER RUNNING `gbrain sync --all`

Usually means uncommitted local changes are sitting in a repo. Fix:

```bash
cd <repo-path>
git status --porcelain
```

If that shows output, commit and push it with commit all (section 2), then:

```bash
gbrain sync --source <source-id>
gbrain doctor
```

Full mechanic: [[[mybizz-config-docs:gbrain/gbrain-reference|Reference: Commands, Mechanics, Incidents, Troubleshooting]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-reference.md) → Troubleshooting.

### FIX: A SYNC ENDS WITH AN ERROR

Read the last run first:

```bash
LOG=$(ls -t /mnt/c/mybizz/logs/gbrain-logs/sync-*.log | head -1)
grep -E '^ERROR|not found|BLOCKED|Could not resolve' "$LOG" | cut -c1-200
```

- **`Source "<id>" not found or is archived`, for every source:** the brain default names a deleted source (seen 2026-09-30). `gbrain config get sources.default`, then `gbrain sources default default`.
- **`git pull failed … Could not resolve host`:** a passing network problem; the sync is incomplete and safe to retry. The script no longer pulls.
- **`Sync BLOCKED … 1 file(s) failed`:** one file has invalid frontmatter. `gbrain frontmatter validate <repo-path>` names it; quote the offending value (for example a title with a colon), commit, sync again.

Full mechanics: [[[mybizz-config-docs:gbrain/gbrain-reference|Reference: Commands, Mechanics, Incidents, Troubleshooting]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-reference.md) → Resolved Incidents.

### FIX: OPENCODE OPENS THE WRONG / STALE PROJECT

**Run this proactively, right after renaming or moving any project's own
root folder — don't wait for the symptom below to show up:**

```bash
bash /mnt/c/mybizz/scripts/opencode-db-cleanup.sh
```

On-demand only, deliberately not scheduled — a false positive (e.g. a
temporarily unmounted drive) could otherwise delete real history
unattended.

**Symptom (if this wasn't run proactively):** starting `opencode web`
opens a project that no longer exists, or was renamed long ago (e.g.
showing an old `C:\projects\...` path after the machine's layout moved
to `C:\dev\...`).

**Cause:** OpenCode has no built-in cleanup for stale `project`/`session`
database rows (confirmed upstream gap — see
`C:\mybizz\mybizz-os\opencode-project-session-data-integrity.md`).

**Fix:** run the cleanup script — see that same document for the exact
command and full path.

### FIX: GSTACK SKILLS MISSING, OUTDATED, OR ONLY PARTIALLY WORKING IN OPENCODE

**Symptom:** typing a known GStack skill name in OpenCode chat does
nothing, or only a handful of skills work while most don't.

**Fix — re-run GStack's own installer for the OpenCode host:**

```bash
cd /mnt/c/mybizz/gstack && ./setup --host opencode
```

This regenerates and re-links every skill from the source repo. Safe to
re-run any time; it does not touch project files.

**GSTACK COMMAND NAMING — READ BEFORE TYPING A SKILL NAME.** The
installed folder is prefixed (`gstack-qa/`), but the actual slash
command is the **bare name** from that skill's own frontmatter —
`/qa`, not `/gstack-qa`. Confirmed directly: the prefixed form returns
nothing. See GStack Skills Reference for the full catalog using
correct names.

### FIX: GSTACK BROWSER SKILLS WON'T LAUNCH

**Symptom:** setup hangs after "Installing Playwright Chromium..." or
completes but browser skills (`/browse`, `/qa`, `/scrape`, `/canary`)
fail.

**Check 1 — Node version** (known bad: `24.16.0`, playwright#41000):

```bash
node --version
```

If `24.16.0`:

```bash
nvm install 24.15.0
nvm alias default 24.15.0
```

Verify: `nvm alias default` → `default -> 24.15.0 (-> v24.15.0)`.

**Check 2 — missing system libraries** (error like
`libnspr4.so: cannot open shared object file`):

```bash
sudo apt-get update
sudo apt-get install -y libnss3 libnspr4 libatk1.0-0 libatk-bridge2.0-0 \
  libcups2 libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 \
  libxrandr2 libgbm1 libasound2t64
```

**Verify both, without re-running full setup:**

```bash
node -e "const {chromium} = require('/mnt/c/mybizz/gstack/node_modules/playwright'); chromium.launch().then(b => { console.log('LAUNCHED OK'); b.close(); }).catch(e => console.error('LAUNCH FAILED:', e.message))"
```

**If a Chromium install was interrupted partway:**

```bash
rm -rf ~/.cache/ms-playwright/chromium-1208
```

(adjust version number to whatever the current attempt showed)

### FIX: GBRAIN CODE SOURCE HAS NO REAL .PY FILES DESPITE REAL CODE EXISTING

Symptom: dream-cycle symbol resolution finds nothing, or a code
source's page count is suspiciously low. Usually a missing `strategy`
field on the source (defaults to markdown-only, silently skips code).

Full diagnosis and 3-step fix: [[[mybizz-config-docs:gbrain/gbrain-reference|Reference: Commands, Mechanics, Incidents, Troubleshooting]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-reference.md) → Resolved
Incidents.

### FIX: A SCRIPT KILLS THE LIVE GBRAIN CONNECTION MID-SESSION

Symptom: running a GBrain sync wrapper mid-session unexpectedly breaks
search for the rest of that session. Usually a leftover PGLite-era
`pkill -f "gbrain serve"` step with no restart — no longer needed under
Postgres (multi-writer). Remove that step from any script.

Full story: [[[mybizz-config-docs:gbrain/gbrain-explainer|Explainer]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-explainer.md) §3.

### SCHEDULED TASKS RUNNING VIA WSL FROM WINDOWS TASK SCHEDULER

**Symptom:** a Task Scheduler job that calls `wsl.exe` runs against the
wrong Linux user/home directory, or fails outright with a
`WSL_E_USER_NOT_FOUND` error.

**Cause:** a bare `wsl.exe` call depends on which WSL installation is the
default and on that installation's default user. Naming both makes the
task independent of those settings. This machine has one WSL installation,
`Ubuntu`, and it is the default.

**Fix:** always specify both the installation and the user explicitly in any
Task Scheduler action that invokes WSL:

```
wsl.exe -d Ubuntu -u  bash <full-script-path>
```

Never register a scheduled task with a bare `wsl.exe` call.

### MCP / GBrain Not Responding in OpenCode

Restart OpenCode from WSL:

```bash
pkill -f "opencode web"
opencode web --hostname 0.0.0.0
```

### Refresh OpenCode's cache

Use when OpenCode behaves strangely or a provider package is broken. It clears cache, state and temporary files, and keeps your settings, login and sessions. Stop OpenCode first.

```bash
pkill -f "opencode web"
rm -rf -- "$(opencode debug paths cache)" "$(opencode debug paths state)" "$(opencode debug paths tmp)" && echo "OpenCode cache, state, and temporary files cleared."
opencode web --hostname 0.0.0.0
```

Then start OpenCode again (section 1). Full options: `opencode-reset-management.md`.

### Tool details

- Cupcake on and off: [[[mybizz-config-docs:cupcake/cupcake-reference]]](C:/mybizz/mybizz-config-docs/cupcake/cupcake-reference.md), "Disabling Cupcake".
- i-have-adhd switches, update, verification and uninstall: i-have-adhd-reference.
- GBrain's AI providers: [[[mybizz-config-docs:gbrain/gbrain-config]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-config.md), Models.

---

## 6. Patterns to remember

### PATTERN: BULK RETROFIT / MASS-EDIT TASKS (e.g. frontmatter passes)

An agent's own summary count of a multi-file retrofit is not reliable
evidence the work is correct. Always recount against the itemized
detail, and treat a post-apply diff check against backups as required,
not optional — it's what actually catches a phantom candidate (a
proposed change for text that isn't really there).

### PATTERN: AI AGENT FILE EDITS MAY LAND BEFORE THE PERMISSION PROMPT SHOWS

Symptom: a chat log shows an edit applied *above* a permission popup
asking to view that same file — the write happened before you were
asked to approve it. Never trust the agent's own summary in this case;
verify independently, outside the session:

```bash
git diff <file>
```

## Links

- **Uses:** [[[mybizz-os-docs:operating-procedures/opening-and-closing]]](C:/mybizz/mybizz-os-docs/operating-procedures/opening-and-closing.md) (sessions); [[[mybizz-os-docs:operating-procedures/commit-all-repositories]]](C:/mybizz/mybizz-os-docs/operating-procedures/commit-all-repositories.md) (committing); [[[mybizz-os-docs:operating-procedures/morning-tasks-explainer]]](C:/mybizz/mybizz-os-docs/operating-procedures/morning-tasks-explainer.md) (backups); [[[mybizz-os-docs:os-reference-docs/projects-config]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-config.md) (workspaces); [[[mybizz-config-docs:gbrain/gbrain-reference]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-reference.md) (GBrain); [[[mybizz-config-docs:cupcake/cupcake-reference]]](C:/mybizz/mybizz-config-docs/cupcake/cupcake-reference.md) (grants); [[[mybizz-config-docs:postgresql/postgresql-reference]]](C:/mybizz/mybizz-config-docs/postgresql/postgresql-reference.md) (database); [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) (products); [[[pdlf:app-factory/phase-b-discover-and-define/b11-config]]](C:/pdlf/app-factory/phase-b-discover-and-define/b11-config.md) (project setup).
- **Topics:** documents; PDLF.
