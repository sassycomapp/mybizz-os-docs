---
title: "projects-explainer"
updated: "2027-01-01"
doc-id: "mb-e4ef09b2"
type: system
tags: ["PDLF", "documents"]
aliases: ["mb-e4ef09b2"]
---
# Projects — Explainer

The orientation for a Claude session that works on Mybizz's four application projects or on PDLF, the process that builds them. Read this first, then `projects-config.md` (what exists and where each fact lives), `projects-reference.md` (how the work is done and checked) and `projects-learnings.md` (what this setup has taught).

This set is a map. It explains, and it points to the canonical file of every fact. It never holds a fact's value where another file owns it. When this set and a canonical file disagree, the canonical file is right and this set is corrected.



---

## 1. What it is

Mybizz (Mybizz-Live Ltd) sells online business software to small businesses. The software is four products, each built as its own project:

- **Mybizz-FDA** (`mb-1-fda`): an AI front desk for consulting and service businesses.
- **Mybizz-Subs** (`mb-2-subs`): a platform for businesses that live on memberships and subscriptions.
- **Mybizz-CS** (`mb-3-cs`): the whole business in one system for consultants and service businesses.
- **Mybizz-Ecom** (`mb-4-ecom`): online shop and back-office software for businesses that sell goods online and at the counter.

A fifth project, `mb-5-mgmt`, is Mybizz's own management application (Mgmt). It is a separate project, and it alone deals with Paddle, through which Mybizz bills its clients.

Every product is an Anvil application, built in five parts: App 1, where the application is developed; App 2, the master template every client instance runs; App 3, the client app every client instance runs inside the release image (its startup module, table definitions and scheduled tasks); App 4, one client's own instance on its own server and database; and Mgmt, the shared management application. A project holds its project library (documents and decisions), App 1, App 2, App 3 and a deploy repository, which holds the release image definition from Step 48 on.

PDLF (the Project Development Lifecycle Framework) is the factory that builds the projects. It has 49 steps in seven phases, from discovery to launch, with gates where David approves before the work moves on. A ledger database records where each project stands: which steps are complete and which gates are passed.

The work is done by Claude in Claude Code, inside one workspace per project. David is the project manager: he decides intent, approves, runs `commit-all.sh` and places `CLAUDE.md` files; Claude runs every other command, with his approval; in a PDLF run his `/pdlf-init` is that approval for the work inside the project. Claude is the engineer and architect.

## 2. What it can do

- Carry an application from its concept to a released product, one PDLF step per session, with every decision recorded in the project library and every step's state recorded in the ledger.
- Keep each project's work inside that project: a project workspace can write only to its own project's folder, so one project's session can never damage another's.
- Remember across sessions: GBrain, the knowledge base, indexes every documentation repository and the five project libraries, so a session searches what earlier sessions decided before reading files.
- Close every session the same way: a close-out writes the session's record and facts, updates the project's documents, and ends with David committing and pushing everything at once.
- Prove its own safety: a short proof test, run in each workspace, shows that the protections hold.

## 3. Suitability

- **Best for:** building and maintaining the four Mybizz applications and PDLF itself, where every change must be traceable to a decision and a document.
- **Good for:** cross-project work (a global design change, an audit, a schema decision), done from a workspace that is not a project workspace and so may write across projects.
- **Not good for:** quick experiments in an application. Those belong in the Anvil editor, followed by a pull to the PC. Not for business or marketing work either: that has its own workspaces and lives in `C:\data-mybizz-mgt`.

## 4. Why it works this way

- **One fact, one home.** Every fact is written once, in the document that owns it; everything else points there. A fact written twice drifts, and a drifted copy brings back faults that were already fixed. This is why this set points instead of copying, and why there is exactly one task list.
- **One client, one instance.** Mybizz is never multi-tenant. Each client has its own instance, its own database and its own storage. This shapes the five-app structure: the master template is shared, but nothing else is.
- **Global first.** A design that serves several products is written once in `project-library-global`, then applied by each product. A product's own library holds only what is its own.
- **One project per workspace, and refusals rather than questions.** A project session can write only to its own project. Everything else is refused outright, because in the Claude app a question asking for approval cannot be trusted to reach David. Files that steer agents (`CLAUDE.md`, `AGENTS.md`) are never written by an agent: the agent drafts, David copies.
- **Two ways of saving.** In a PDLF run Claude saves the project's own repositories with `pdlf-commit.sh`, after its tests and a scan for secrets, so a finished step is never left unsaved. Everything else is David's: App 2, release tags, and every shared repository. David runs one command that commits, updates GBrain and pushes every documentation repository, only while no session is writing. This keeps every change reviewed and stops a half-finished state from being published.
- **Anvil is where an app lives.** An application's code is changed in the Anvil editor or through PDLF's agents, and reaches the PC by a pull from GitHub. The PC copy of an app is a working copy, not the master.
- **Projects share nothing.** Each project is its own application, with its own design, developed in its own App 1. A feature two projects need is designed once in `project-library-global`, and each project builds its own instance of it. The order in which projects are built or launched is a business decision and appears in no development document.
- **One thing at a time.** David works through one item, one result and one response before the next. Mixing projects or topics in one exchange causes mistakes.

## 5. What has to happen

- David starts a PDLF run in the project's workspace with `/pdlf-init`. That session is Claude, which does each step whole. The Librarian supplies the rules, the QC inspects the finished step and locks it, and Claude reports after it and goes on to the next planned stop. After the stop David starts a new session.
- Every open task of a project goes in that project library's `planned-work` folder, one file per task; a task with no project home goes on the master task list. Each states why it waits and what releases it; a task that can be done now is done now.
- Working files are deleted once their work is done, so no stale document misleads a later session.
- When a protection, a workspace or the Claude app changes, the proof test is run again in every project workspace.
- When an app changes in Anvil, David pulls it to the PC; when Anvil reports an app out of step with GitHub, David merges and never discards.
- Secrets live only in the private secrets file and the password manager, never in documents, shell start files or settings.

## Links

- **Uses:** [[[mybizz-os-docs:os-reference-docs/projects-config]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-config.md) (values); [[[mybizz-os-docs:os-reference-docs/projects-reference]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-reference.md) (procedures); [[[mybizz-os-docs:os-reference-docs/projects-learnings]]](C:/mybizz/mybizz-os-docs/os-reference-docs/projects-learnings.md) (learnings).
- **Topics:** PDLF; documents.
