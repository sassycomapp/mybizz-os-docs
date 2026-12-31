---
title: "grant-paths"
doc-id: "mb-f8fd29c2"
updated: "2026-12-31"
type: procedure
tags: ["security", "PDLF"]
aliases: ["mb-f8fd29c2"]
---
# Grant Paths

These commands are for OpenCode only. Claude Code has no grants: its approvals follow the global `CLAUDE.md`, section 2.

When an OpenCode agent is blocked by Cupcake, it stops and asks the developer for permission. Its request names the exact folder (or domain) it needs and the number of writes (or requests) it needs. The developer then grants exactly that, with one of these commands:

```
mg-grant --path <folder> --count N
mg-revoke --path <folder>

net-grant --domain <domain> --count N
net-revoke --domain <domain>
```

Why: a grant that names its folder and count gives the agent only what the task needs, and the developer can see exactly what is being opened.

## Links

- **Uses:** [[[mybizz-config-docs:cupcake/cupcake-reference]]](C:/mybizz/mybizz-config-docs/cupcake/cupcake-reference.md) (the rules that block); [[[mybizz-os-docs:operating-procedures/standing-instruction]]](C:/mybizz/mybizz-os-docs/operating-procedures/standing-instruction.md) (standing rules).
- **Topics:** security; PDLF.
