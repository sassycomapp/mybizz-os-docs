---
title: "projects-config"
updated: "2026-12-30"
doc-id: "mb-12d8eda0"
type: system
tags: ["PDLF", "business"]
aliases: ["mb-12d8eda0"]
---
# Projects — Config

What exists in the Mybizz projects and PDLF setup, and the canonical home of every value. A value stated here is a name or a path that identifies a part. Every value that changes with the work (step states, gate states, versions, counts, settings) is held only in its canonical home, named in the last column; read it there.

## Identity

| Field | Value |
|---|---|
| Issuer | Mybizz |
| Standard taken from | The canonical files named in this document |
| Last verified | 2026-12-14 |

## The projects

| Slug | Product | Claude Code workspace | Business folder | Canonical home of its facts |
|---|---|---|---|---|
| `mb-1-fda` | Mybizz-FDA | `Projects-FDA` | `C:\dev\dev-mb-1-fda` | [[[mb-1-fda-project-library:docs-local/mb-1-fda-concept]]](C:/dev/dev-mb-1-fda/mb-1-fda-project-library/docs-local/mb-1-fda-concept.md), [[[mb-1-fda-project-library:docs-local/mb-1-fda-architecture-reference]]](C:/dev/dev-mb-1-fda/mb-1-fda-project-library/docs-local/mb-1-fda-architecture-reference.md) |
| `mb-2-subs` | Mybizz-Subs | `Projects-Subs` | `C:\dev\dev-mb-2-subs` | [[[mb-2-subs-project-library:docs-local/mb-2-subs-concept]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/docs-local/mb-2-subs-concept.md), [[[mb-2-subs-project-library:docs-local/mb-2-subs-architecture-reference]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/docs-local/mb-2-subs-architecture-reference.md) |
| `mb-3-cs` | Mybizz-CS | `Projects-CS` | `C:\dev\dev-mb-3-cs` | [[[mb-3-cs-project-library:mb-3-cs-config]]](C:/dev/dev-mb-3-cs/mb-3-cs-project-library/mb-3-cs-config.md), [[[mb-3-cs-project-library:agents]]](C:/dev/dev-mb-3-cs/mb-3-cs-project-library/AGENTS.md), [[[mb-3-cs-project-library:docs-local/mb-3-cs-concept]]](C:/dev/dev-mb-3-cs/mb-3-cs-project-library/docs-local/mb-3-cs-concept.md), [[[mb-3-cs-project-library:docs-local/mb-3-cs-architecture-reference]]](C:/dev/dev-mb-3-cs/mb-3-cs-project-library/docs-local/mb-3-cs-architecture-reference.md) |
| `mb-4-ecom` | Mybizz-Ecom | `Projects-Ecom` | `C:\dev\dev-mb-4-ecom` | [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-concept]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-concept.md), [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-architecture-reference]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-architecture-reference.md) |
| `mb-5-mgmt` | Mybizz management app (Mgmt) | `Projects-Mgmt` | `C:\dev\dev-mb-5-mgmt` | [[[mb-5-mgmt-project-library:agents]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/AGENTS.md), [[[default:specifications-global/spec-five-app-architecture-model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md) |

Products, prices and build method: [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md).

## Repositories

| Item | Value | Canonical home |
|---|---|---|
| Repositories of each project | `{slug}-project-library`, `{slug}-app1`, `{slug}-app2`, `{slug}-app3`, `{slug}-deploy` | [[[mybizz-os-docs:os-reference-docs/repo-organization]]](C:/mybizz/mybizz-os-docs/os-reference-docs/repo-organization.md) (every repository, GitHub address, branch, GBrain source) |
| Five-app structure | App 1 to App 5 | [[[default:specifications-global/spec-five-app-architecture-model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md), [[[default:specifications-global/spec-client-app-and-deploy]]](C:/dev/project-library-global/specifications-global/spec-client-app-and-deploy.md) |
| Names of apps, repositories and parties | — | [[[default:specifications-global/spec-nomenclature]]](C:/dev/project-library-global/specifications-global/spec-nomenclature.md) |
| Shared design, schema, specifications, ADRs, policies | `C:\dev\project-library-global` | [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md), section 6 |
| App dependencies (theme, routing) | `m3-custom-theme`, Anvil Routing | Each app's `anvil.yaml`; the check is PDLF Step 11 ([[[pdlf:app-factory/phase-b-discover-and-define/b11-reference]]](C:/pdlf/app-factory/phase-b-discover-and-define/b11-reference.md), item 10) |
| Folder and document map of the whole system | — | [[[mybizz-os-docs:os-reference-docs/docmap]]](C:/mybizz/mybizz-os-docs/os-reference-docs/docmap.md), [[[mybizz-os-docs:os-reference-docs/mybizz-structure]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-structure.md) |

## PDLF

| Item | Value | Canonical home |
|---|---|---|
| PDLF root | `C:\pdlf` (`app-factory` = the steps, `pdlf-library` = its documents) | [[[pdlf:app-factory/app-factory-readme]]](C:/pdlf/app-factory/app-factory-readme.md), [[[pdlf:agents]]](C:/pdlf/AGENTS.md) |
| Operating PDLF | — | [[[pdlf:pdlf-library/docs-local/pdlf-user-manual]]](C:/pdlf/pdlf-library/docs-local/pdlf-user-manual.md) |
| Orchestrator (Step 1) | skill `pdlf-init`; source `C:\pdlf\pdlf-library\skills-local\pdlf-init\SKILL.md`; installed at `~/.claude/skills/pdlf-init/` | [[[pdlf:app-factory/phase-a-init/a01-reference]]](C:/pdlf/app-factory/phase-a-init/a01-reference.md) (entry points, re-run procedure in section 6) |
| Step discipline | — | [[[pdlf:pdlf-library/specifications-local/spec-execution-discipline]]](C:/pdlf/pdlf-library/specifications-local/spec-execution-discipline.md) |
| Canonical sources and memory rules | — | [[[pdlf:pdlf-library/policy-local/pol-memory-and-knowledge]]](C:/pdlf/pdlf-library/policy-local/pol-memory-and-knowledge.md) |
| Ledger (step and gate state) | PostgreSQL database `pdlf`, Windows, port 5433, reached by `/mnt/c/mybizz/scripts/pdlf-sql.sh` | [[[mybizz-config-docs:postgresql/postgresql-reference]]](C:/mybizz/mybizz-config-docs/postgresql/postgresql-reference.md) |
| Skills PDLF uses | — | [[[mybizz-os-docs:os-reference-docs/skills-catalog]]](C:/mybizz/mybizz-os-docs/os-reference-docs/skills-catalog.md) |

## Claude Code

| Item | Value | Canonical home |
|---|---|---|
| Version, settings, permission rules, sandbox, hooks | — | [[[mybizz-config-docs:claude-code/claude-code-config]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-config.md) |
| Why it is set up this way | — | [[[mybizz-config-docs:claude-code/claude-code-explainer]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-explainer.md), [[[mybizz-config-docs:claude-code/claude-code-learnings]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-learnings.md) |
| David's standing instructions | `~/.claude/CLAUDE.md` | Itself |
| Workspaces root | `/home/dev-p/claude-workspace` | This document |
| Project workspace contents | `.claude/settings.local.json` (writes only to its own business folder) and `CLAUDE.md` (loads the project library's `AGENTS.md`) | Settings: [[[mybizz-config-docs:claude-code/claude-code-config]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-config.md) |
| Agent rules of a project | `{slug}-project-library/AGENTS.md` | The project library; drafted by Claude, put in place by David |
| Protection of `CLAUDE.md` and `AGENTS.md` | `/mnt/c/mybizz/scripts/protected-files-hook.sh` (refuses every agent write) | [[[mybizz-config-docs:claude-code/claude-code-config]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-config.md) |
| Skill check | `/mnt/c/mybizz/scripts/verify-claude-skills.sh` | [[[mybizz-config-docs:claude-code/claude-code-reference]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-reference.md) |

## Workspaces

| Workspace | Used for | Writes to |
|---|---|---|
| `Projects-CS` | PDLF run of `mb-3-cs` | `C:\dev\dev-mb-3-cs` only |
| `Projects-FDA` | PDLF run of `mb-1-fda` | `C:\dev\dev-mb-1-fda` only |
| `Projects-Ecom` | PDLF run of `mb-4-ecom` | `C:\dev\dev-mb-4-ecom` only |
| `Projects-Subs` | PDLF run of `mb-2-subs` | `C:\dev\dev-mb-2-subs` only |
| `Projects-Mgmt` | Scoping and PDLF run of `mb-5-mgmt` | `C:\dev\dev-mb-5-mgmt` only |
| `Projects-Global` | Work across projects: global design, audits, this setup | `C:\dev`, `C:\pdlf`, `C:\mybizz`, `C:\data-mybizz-mgt` |
| `Systems-PDLF` | Building PDLF itself | The global settings' folders |
| `Systems-OS+Config` | The OS and configuration documents | The global settings' folders |
| `Mybizz-Business`, `Mybizz-Mktg`, `Mybizz-Video` | Business, marketing and video work | The global settings' folders |
| `claude-code-setup` | Claude Code's own setup | The global settings' folders |

## Memory, documents and commits

| Item | Value | Canonical home |
|---|---|---|
| GBrain (knowledge base) | WSL; sources include every documentation repository and the five project libraries | [[[mybizz-config-docs:gbrain/gbrain-config]]](C:/mybizz/mybizz-config-docs/gbrain/gbrain-config.md); source list: `gbrain sources list` |
| Link and front-matter check | `mb-doc-check`, on every documentation repository listed in `/mnt/c/mybizz/scripts/mb-doc-check.sources` | [[[mybizz-config-docs:mb-doc-check/doc-check-reference]]](C:/mybizz/mybizz-config-docs/mb-doc-check/doc-check-reference.md) |
| Session close | skill `mb-close-out` | [[[mybizz-config-docs:mb-close-out/mb-close-out-explainer]]](C:/mybizz/mybizz-config-docs/mb-close-out/mb-close-out-explainer.md) |
| Commit and push | `/mnt/c/mybizz/scripts/commit-all.sh` (documentation and skill repositories, not app repositories) | [[[mybizz-config-docs:commit-all/commit-all-config]]](C:/mybizz/mybizz-config-docs/commit-all/commit-all-config.md), [[[mybizz-os-docs:operating-procedures/commit-all-repositories]]](C:/mybizz/mybizz-os-docs/operating-procedures/commit-all-repositories.md) |
| Commit and push in a PDLF run | `/mnt/c/mybizz/scripts/pdlf-commit.sh` (the project's own library, App 1, App 3, deploy repository, or `mb-5-mgmt`; never App 2, never a tag) | [[[mybizz-config-docs:claude-code/claude-code-reference]]](C:/mybizz/mybizz-config-docs/claude-code/claude-code-reference.md) |
| A project's planned work | `{slug}-project-library\planned-work\` (PDLF: `C:\pdlf\pdlf-library\planned-work\`), one file per task | Itself |
| Tasks with no other home | `C:\data-mybizz-mgt\desktop\Davids Management.xlsx`, sheet Random Tasks | Itself |
| David's recurring duties | `C:\data-mybizz-mgt\desktop\developers-duties.md` | Itself |
| Secrets | `~/.secrets/env` (keys), the password manager (passwords) | Never read by an agent |
| Account sign-in details | `C:\data-mybizz-mgt\access-info\access-info.md` (holds no secrets) | Itself; Claude reads it to know which accounts exist |

## Links

- **Uses:** [[[mybizz-os-docs:os-reference-docs/projects-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-explainer.md) (orientation); [[[mybizz-os-docs:os-reference-docs/projects-reference]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-reference.md) (procedures); [[[mybizz-os-docs:os-reference-docs/projects-learnings]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-learnings.md) (what holds); [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) (products and prices).
- **Topics:** PDLF; business.
