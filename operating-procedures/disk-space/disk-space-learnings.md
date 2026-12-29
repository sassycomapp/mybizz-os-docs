---
title: "disk-space-learnings"
updated: "2026-12-28"
doc-id: "mb-ff2e3a92"
type: procedure
tags: ["hosting"]
aliases: ["mb-ff2e3a92"]
---
# Disk Space — Learnings

What the disk space set-up has shown to hold, and why. Read in full before changing the set-up.

| ID | Learning | Why it holds | Source |
|---|---|---|---|
| L1 | `~/.cache/huggingface` and `~/.cache/ms-playwright` are never cleaned. | They hold the Kokoro voice models and the browser gstack uses; deleting them forces large downloads and breaks narration and browsing until then. | Measurement, 2026-12-15 |
| L2 | `wsl --shutdown` ends the Claude Code session, because Claude Code runs inside WSL. | The disk space procedure therefore stops before the shutdown and is resumed in a new Claude Code session at Step 6. | Disk space procedure design, 2026-12-15 |
| L3 | WSL "sparse mode" (`--set-sparse`) is not used. | Microsoft marks it as unsafe because of a risk of data corruption. | Microsoft WSL documentation |
| L4 | Apps are removed only by exact name, never by pattern. | Ubuntu from the Microsoft Store is itself an app; removing it by pattern deletes the Ubuntu virtual disk and everything in it. | One-time procedure |
| L5 | Commands needing `sudo` or PowerShell (Admin) are the developer's. | Claude Code is refused `sudo`, and its PowerShell runs without administrator rights. | Claude Code settings, 2026-12-15 |

## Links

- **Uses:** [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-config]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-config.md) (values); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-explainer]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-explainer.md) (how it works); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md) (procedures).
- **Topics:** hosting.
