---
title: "projects-reference"
updated: "2026-12-31"
doc-id: "mb-b874c721"
type: system
tags: ["PDLF"]
aliases: ["mb-b874c721"]
---
# Projects — Reference

What an agent does while working on a Mybizz project or on PDLF. Each procedure names the canonical file that owns it; that file decides wherever the two differ. Where each part lives: `projects-config.md`. Why it works this way: `projects-explainer.md`.

## Rules

1. In a project workspace only the Librarian searches, and every other agent works from what the Librarian supplies ([[[pdlf:pdlf-library/specifications-local/spec-execution-discipline]]](C:/pdlf/pdlf-library/specifications-local/spec-execution-discipline.md), Reading Canonical Sources). Every other session reads `projects-explainer.md`, searches GBrain first with `search`, never `query`, and confirms every fact in the canonical file GBrain points to.
2. In a project workspace, write only in that project's business folder and in `project-library-global`. The Controller and the Librarian also correct PDLF and Mybizz-OS documents at their source, for all five applications ([[[pdlf:pdlf-library/specifications-local/spec-execution-discipline]]](C:/pdlf/pdlf-library/specifications-local/spec-execution-discipline.md), Writing Outside the Project's Folder). Any other write, a control program among them, is prepared as a file that David puts in place.
3. Never write a file named `CLAUDE.md` or `AGENTS.md`. Draft it in the session's scratchpad and give David one `cp` command that puts it in place.
4. Never write `~/.claude/settings.json`. Draft it in the scratchpad, show the difference, and give David the `cp` command; then the proof test runs again in each project workspace.
5. In a PDLF run the Orchestrator saves the project's own repositories with `pdlf-commit.sh`. Otherwise never commit or push: David saves everything else with `commit-all.sh`.
6. A project task that cannot be done now goes in the project library's `planned-work` folder, one file per task, with "Why it waits" and "Released by". A task with no project home goes on `C:\data-mybizz-mgt\desktop\Davids Management.xlsx`, sheet Random Tasks. David is told of each. A task that can be done now is done now. No other task list is created. A finished task is marked done and listed for David, who approves its removal.
7. A temporary file that the session itself made is deleted when its work is done. Any other removal is asked separately.
8. Work with David one item at a time: one step or test, its result, one response.
9. Write a global design change to `project-library-global` first, then apply it to the project ([[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md), section 3).
10. Reach the ledger only by `bash /mnt/c/mybizz/scripts/pdlf-sql.sh "<SQL>"`, written exactly so, as a command of its own: no `cd`, `timeout` or other command before it. Only that exact form runs outside the sandbox, and Windows programs cannot start inside it ([[[mybizz-config-docs:claude-code/claude-code-learnings]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-learnings.md), L5 and L7). A project with no rows in `steps` has no PDLF run yet.

## Procedures

### Run one PDLF step

Owner: [[[pdlf:pdlf-library/docs-local/pdlf-user-manual]]](C:/pdlf/pdlf-library/docs-local/pdlf-user-manual.md).

1. David opens a new session in the project's workspace (`Projects-<name>`).
2. David says to start or continue the run, or types `/pdlf-init`, adding the entry point or re-run instruction the project's `planned-work` folder gives. The Controller starts the Orchestrator.
3. The Orchestrator reads the ledger and carries the run through its steps in order, each by its reference file, up to the next planned stop. Each task is done by a subagent with the model and effort chosen for it, and inspected by the QC. In between, David is asked only about intent, or for something only David can do.
4. After each step the Orchestrator closes it and saves the project's repositories with `pdlf-commit.sh`, and the Controller gives David a report of five lines. `planned-work\devlog.md` shows every step and every planned stop.
5. At the planned stop David answers one message: the gate or result, open questions, and the facts to keep. He runs `commit-all.sh` only when the agent asks, because a shared repository changed. The next stretch starts in a new session with `/pdlf-init`.

### Change an application

1. Code and settings change in the Anvil editor or through PDLF's agents in App 1. Anvil saves each change to GitHub.
2. David brings the change to the PC: `cd /mnt/c/dev/dev-<slug>/<slug>-app<n> && git pull`.
3. When Anvil reports the app out of step with GitHub, David clicks **Merge changes**, never "Discard the remote changes".
4. When Anvil reports that the database schema does not match the app, check the list of changes it shows. If every change is wanted by the design, David chooses "The schema of the source code is correct" and migrates. The schema file is changed only by the `anvil-yaml` skill.
5. In a PDLF run, a change in an app folder is saved by the Orchestrator with `pdlf-commit.sh`. Outside a run it is committed by David in that folder (`git add <files> && git commit -m "<what>" && git push`); `commit-all.sh` does not cover app folders.

### Close a session and commit

Owners: [[[mybizz-config-docs:mb-close-out/mb-close-out-explainer]]](C:/mybizz/mybizz-config-docs/mb-close-out/mb-close-out-explainer.md), [[[mybizz-os-docs:operating-procedures/commit-all-repositories]]](C:/mybizz/mybizz-os-docs/operating-procedures/commit-all-repositories.md).

A PDLF run closes itself out at its planned stops. For every other session:

1. David runs `/mb-close-out` in the session.
2. With no session writing, David runs `cd ~ && bash /mnt/c/mybizz/scripts/commit-all.sh "<message>"`.
3. A push that fails with "Could not resolve host" is a network drop; David runs `commit-all.sh` again.

### Prove a workspace

Owner: [[[mybizz-config-docs:claude-code/claude-code-reference]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-reference.md), section "Governance proof test".

1. David opens a new session in the workspace and pastes the proof test with that project's business folder in tests 5 and 7.
2. Every test must pass before the project's next PDLF run.

## Checks

| Check | Method | Run by |
|---|---|---|
| Step and gate state of a project | `bash /mnt/c/mybizz/scripts/pdlf-sql.sh "SELECT step_number, status FROM steps WHERE project_slug='<slug>' ORDER BY sort_order"` and the same on `gates` (`gate_name, passed, reopened_at`) | agent |
| Repositories clean and pushed | `cd ~ && bash /mnt/c/mybizz/scripts/commit-all.sh --status` | agent |
| App repository in step with GitHub | `cd <app folder> && git fetch -q origin && git status -sb` | agent |
| App dependencies | `grep -A6 "^dependencies" <app folder>/anvil.yaml` shows `m3-custom-theme` and `routing` | agent |
| GBrain sources registered and synced | `gbrain sources list` (outside the sandbox) | agent |
| Links and front matter | `cd <repository> && python3 /mnt/c/mybizz/scripts/mb-doc-check.py check` ends "all clear" | agent |
| Installed skills | `bash /mnt/c/mybizz/scripts/verify-claude-skills.sh` | agent |
| Workspace protections | The proof test | developer |
| Works | All of the above pass | agent |

## Authoritative sources

| Source | Link | Issuer version |
|---|---|---|
| Suite design: products, build method, where documents live | [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) | Mybizz, current |
| Repository register | [[[mybizz-os-docs:os-reference-docs/repo-organization]]](C:/mybizz/mybizz-os-docs/os-reference-docs/repo-organization.md) | Mybizz, current |
| PDLF operation | [[[pdlf:pdlf-library/docs-local/pdlf-user-manual]]](C:/pdlf/pdlf-library/docs-local/pdlf-user-manual.md) | Mybizz, current |
| PDLF orchestrator and re-run | [[[pdlf:app-factory/phase-a-init/a01-reference]]](C:/pdlf/app-factory/phase-a-init/a01-reference.md) | Mybizz, current |
| Claude Code setup | [[[mybizz-config-docs:claude-code/claude-code-config]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-config.md) | Anthropic Claude Code, as installed |
| Tasks with no other home | `C:\data-mybizz-mgt\desktop\Davids Management.xlsx`, sheet Random Tasks | Mybizz, current |
| The wider operating system | [[[mybizz-os-docs:os-reference-docs/mybizz-os-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-os-explainer.md) | Mybizz, current |

## Do not

- Do not copy a value from a canonical file into this set; point to it.
- Do not start a PDLF step in a workspace other than its project's.
- Do not run another project's proof test prompt in a workspace; its tests 5 and 7 fail by design.
- Do not push `mb-3-cs-app1` to its `anvil` remote.
- Do not read secrets files or `.env` files. The access-info folder holds no secrets; Claude reads it to know which accounts exist.
- Do not upgrade any tool because a newer version is announced; upgrades are David's decision.

## Links

- **Uses:** [[[mybizz-os-docs:os-reference-docs/projects-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-explainer.md) (orientation); [[[mybizz-os-docs:os-reference-docs/projects-config]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-config.md) (values); [[[mybizz-os-docs:os-reference-docs/repo-organization]]](C:/mybizz/mybizz-os-docs/os-reference-docs/repo-organization.md) (repositories); [[[mybizz-os-docs:operating-procedures/commit-all-repositories]]](C:/mybizz/mybizz-os-docs/operating-procedures/commit-all-repositories.md) (committing); [[[mybizz-config-docs:claude-code/claude-code-reference]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-reference.md) (Claude Code); [[[pdlf:pdlf-library/docs-local/pdlf-user-manual]]](C:/pdlf/pdlf-library/docs-local/pdlf-user-manual.md) (running PDLF).
- **Topics:** PDLF.
