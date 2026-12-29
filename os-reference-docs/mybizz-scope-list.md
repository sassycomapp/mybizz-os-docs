---
title: "mybizz-scope-list"
doc-id: "mb-a5a87568"
updated: "2026-12-28"
type: system
tags: ["documents"]
aliases: ["mb-a5a87568"]

---

**What this list is.** The recorded scope of the Mybizz documentation corpus. The roots
under "In scope" are inside it; the paths under Exceptions are the content that is never
referenced, in any form, at any time; everything else is in scope. **No tool reads this
list** — it stands as the record of the decision.

**In scope:**

"C:\data-mybizz-mgt"

"C:\dev"

"C:\mybizz"

"C:\pdlf"

**Exceptions — one list:**

Criterion: an exception is content we never reference, in any form, at any time, ever.
Nothing else is excluded. Transient state (a project under development) is a scheduling
question — when to work on it — never a scope question. Transient projects stay in scope.

Not exceptions, by definition: version-control internals, dotfolders, and files with no
content are not documents. They are not
listed here. The same applies to treatment states inside scope (templates, quarantine) —
they are handled by rules, not by this list.

Backups, archives, and retired material (snapshots, never live knowledge):

"C:\mybizz\backup-before"

"C:\backup-wsl"
"C:\backup-gbrain"
"C:\mybizz\archive"
"C:\data-mybizz-mgt\archive"
"C:\dev\obsolete"

Private and exempt data:

"C:\_data-mybizz-exempt"
"C:\_data-not mybizz"

Vendor clones, live tooling internals, and executable plumbing (the installed skills are
the reference homes; the clones and scripts are supply):

"C:\mybizz\matt-pocock-skills-source"
"C:\mybizz\anvil-agent-references"
"C:\mybizz\archify"
"C:\mybizz\gstack"
"C:\mybizz\gbrain"
"C:\mybizz\scripts"

Transient working state (regenerated, wiped, or rewritten — never referenceable):

"C:\mybizz\logs"
"C:\pdlf\output"
any folder named WIP or wip, at any depth (includes "C:\data-mybizz-mgt\WIP")
any folder named temp, temp-*, workspace, or Frontmatter-prompts, at any
depth (includes "C:\data-mybizz-mgt\temp")

Notes:

- "C:\dev\dev-mb-4-ecom\mb-4-ecom-project-library" is IN scope; membership is by content.
- mb-3-cs-project-library and all of C:\pdlf other than its
  exceptions above are IN scope despite being in development. Transient state schedules the work; it never removes scope.

## Links

- **Uses:** [[[mybizz-os-docs:os-reference-docs/docmap]]](C:/mybizz/mybizz-os-docs/os-reference-docs/docmap.md) (where folders are); [[[mybizz-os-docs:os-reference-docs/repo-organization]]](C:/mybizz/mybizz-os-docs/os-reference-docs/repo-organization.md) (repositories).
- **Topics:** documents.
