---
title: "wsl-path-references"
doc-id: "mb-8904e69d"
updated: "2026-12-31"
type: system
tags: ["documents"]
aliases: ["mb-8904e69d"]
---
# WSL Path References

Every folder David or an agent works in, by its WSL path, with what it holds. A folder on `C:\` has the WSL path `/mnt/c/...`. A folder in the Linux home opens from Windows as `\\wsl.localhost\Ubuntu\home\dev-p\...`.

---

## 1. Claude Code workspaces

Each Claude Code session opens in one workspace. What each workspace may write to is in [[[mybizz-os-docs:os-reference-docs/projects-config]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-config.md), "Workspaces".

| WSL path | What it is for |
|---|---|
| `~/claude-workspace/Projects-FDA` | Work on `mb-1-fda` (Mybizz-FDA) |
| `~/claude-workspace/Projects-Subs` | Work on `mb-2-subs` (Mybizz-Subs) |
| `~/claude-workspace/Projects-CS` | Work on `mb-3-cs` (Mybizz-CS) |
| `~/claude-workspace/Projects-Ecom` | Work on `mb-4-ecom` (Mybizz-Ecom) |
| `~/claude-workspace/Projects-Mgmt` | Work on `mb-5-mgmt` (Mgmt, the Mybizz management app) |
| `~/claude-workspace/Projects-Global` | Work across projects: global design, audits, setup |
| `~/claude-workspace/Mybizz-Business`, `Mybizz-Mktg`, `Mybizz-Video` | Business, marketing and film work |
| `~/claude-workspace/Systems-OS+Config`, `Systems-PDLF` | Work on the operating documents and on PDLF |
| `~/claude-workspace/claude-code-setup` | Work on the Claude Code setup itself |

## 2. Projects

Each project folder holds the project's Anvil app repositories and its project library. The library holds the project's design, decisions and `planned-work` folder.

| WSL path | What it holds |
|---|---|
| `/mnt/c/dev/dev-mb-1-fda` | `mb-1-fda-app1`, `-app2`, `-app3`, `-deploy`, `mb-1-fda-project-library` |
| `/mnt/c/dev/dev-mb-2-subs` | `mb-2-subs-app1`, `-app2`, `-app3`, `-deploy`, `mb-2-subs-project-library` |
| `/mnt/c/dev/dev-mb-3-cs` | `mb-3-cs-app1`, `-app2`, `-app3`, `-deploy`, `mb-3-cs-project-library` |
| `/mnt/c/dev/dev-mb-4-ecom` | `mb-4-ecom-app1`, `-app2`, `-app3`, `-deploy`, `mb-4-ecom-project-library` |
| `/mnt/c/dev/dev-mb-5-mgmt` | `mb-5-mgmt` (Mgmt, the Mybizz management app) and `mb-5-mgmt-project-library` |
| `/mnt/c/dev/project-library-global` | The one design of every global feature, the suite design, global specifications, ADRs, policies, the test suite and `planned-work` |
| `/mnt/c/dev/dev-m3-custom-theme` | The `m3-custom-theme` package every app's design follows |

## 3. PDLF

| WSL path | What it holds |
|---|---|
| `/mnt/c/pdlf` | PDLF, the app factory: `app-factory` (the steps) and `pdlf-library` |
| `/mnt/c/pdlf/pdlf-library` | PDLF's own documents, decisions, policies and `planned-work` |
| `/mnt/c/pdlf/pdlf-library/wip` | PDLF working files |

## 4. Operating documents, business and skills

| WSL path | What it holds |
|---|---|
| `/mnt/c/mybizz/mybizz-os-docs` | The operating documents: `os-reference-docs` (this file, the docmap, the projects documents) and `operating-procedures` (daily-ops) |
| `/mnt/c/mybizz/mybizz-config-docs` | The configuration documents of each tool (Claude Code, GBrain, Cupcake, commit-all) |
| `/mnt/c/data-mybizz-mgt` | The business: `business`, `marketing`, `desktop` (David's management workbook), `claude-files`, `access-info` (private) |
| `/mnt/c/data-mybizz-mgt/claude-files` | The only copy of `CLAUDE.md` and the Claude commands; `~/.claude` links to them |
| `/mnt/c/mybizz/mb-*` | The sources of the operational skills (`mb-close-out`, `mb-form-builder`, `mb-project-docs` and others) |
| `/mnt/c/mybizz/mb-gbrain-searches` | Claude's GBrain search library |
| `/mnt/c/mybizz/anvil-agent-references`, `gstack`, `archify`, `minimax-skills`, `matt-pocock-skills-source` | Third-party clones, read only |

## 5. Scripts, logs and temporary files

| WSL path | What it holds |
|---|---|
| `/mnt/c/mybizz/scripts` | `commit-all.sh`, `sync-gbrain.sh`, `mb-doc-check.py` and `mb-doc-check.sources`, `build-docmap.py`, `pdlf-sql.sh` (the only way to the PDLF ledger), `pdlf-devlog.sql` and `pdlf-devlog.py` (a project's PDLF devlog, made from the ledger), `pdlf-commit.sh` (saves a project's own repositories in a PDLF run), the morning-task and backup scripts |
| `/mnt/c/mybizz/logs` | Logs: `gbrain-logs`, `github-logs`, `cupcake`, `mb-submit-memory`, `morning-tasks`, `weekly-backup` |
| `/mnt/c/temp` | Temporary files, including drafts David copies into place |

Commit, update GBrain and push everything: `bash /mnt/c/mybizz/scripts/commit-all.sh "message"`. Update GBrain only: `bash /mnt/c/mybizz/scripts/sync-gbrain.sh`.

## 6. Claude Code (Linux home)

| WSL path | What it holds |
|---|---|
| `~/.claude/CLAUDE.md` | Link to `/mnt/c/data-mybizz-mgt/claude-files/CLAUDE.md` |
| `~/.claude/commands` | Links to the Claude commands in `claude-files` |
| `~/.claude/settings.json` | Claude Code settings, permission rules and sandbox |
| `~/.claude/skills` | The skills Claude Code reads, many of them links to `~/.config/opencode/skills` |

## 7. OpenCode and Cupcake (Linux home)

| WSL path | What it holds |
|---|---|
| `~/.config/opencode/AGENTS.md` | OpenCode's agent instructions |
| `~/.config/opencode/skills` | The installed MyBizz skills, read by OpenCode and, through the links in `~/.claude/skills`, by Claude Code |
| `~/.config/opencode/plugin` | OpenCode plugins, including Cupcake's and `i-have-adhd.mjs` |
| `~/.config/cupcake/policies/opencode` and `~/.config/cupcake/policies/claude` | Cupcake's compiled rules for OpenCode and for Claude Code; connecting and disconnecting: [[[mybizz-config-docs:cupcake/cupcake-reference]]](C:/mybizz/mybizz-config-docs/cupcake/cupcake-reference.md) |
| `~/.agents/skills/i-have-adhd` | The `i-have-adhd` skill |

## 8. GBrain, memory and tools (Linux home)

| WSL path | What it holds |
|---|---|
| `~/gbrain` | The live GBrain install (a Git checkout) |
| `~/.gbrain` | GBrain settings; holds keys, private |
| `~/memory-governor` | The memory governor |
| `~/.config/systemd/user` | The memory governor's two service unit files |
| `~/backups` | Pre-upgrade backups and the logs of `commit-all.sh`; private |
| `~/tools/kokoro` | Kokoro, the narration voices for the films |

## Links

- **Uses:** [[[mybizz-os-docs:os-reference-docs/projects-config]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-config.md) (workspaces); [[[mybizz-config-docs:cupcake/cupcake-reference]]](C:/mybizz/mybizz-config-docs/cupcake/cupcake-reference.md) (write grants).
- **Topics:** documents.
