---
title: "disk-space-config"
updated: "2026-12-28"
doc-id: "mb-16cd2769"
type: procedure
tags: ["hosting"]
aliases: ["mb-16cd2769"]
---
# Disk Space — Config

The values of the disk space set-up. How it works: [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-explainer]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-explainer.md). Procedures: [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md).

## Limit and warning

| Item | Value |
|---|---|
| Warning limit | Less than 50 GB free on drive C: (`$MinFreeGB` in `morning-tasks.ps1`) |
| Checked | At every Windows logon, by `MorningTasks` |
| Pop-up text | "HAND TO CLAUDE: Disk space low: N GB free on drive C: (the limit is 50 GB). Open Claude Code and say: run the disk space procedure." |
| Log line | `disk-space` in `C:\mybizz\logs\morning-tasks\morning-tasks.log`, with the free space at each logon |

## Automatic cleaning

| Job | Runs | Set in |
|---|---|---|
| Windows Storage Sense: temporary files; Recycle Bin items older than 30 days; Downloads never | Every day | Windows Settings > System > Storage > Storage Sense |
| Ubuntu download caches: `~/.cache/pip`, `~/.npm/_cacache` | Weekly, after the weekly backup | `C:\mybizz\scripts\morning-tasks.ps1` (log line `cache-clean`) |

Kept, never cleaned: `~/.cache/huggingface` (the Kokoro voice models) and `~/.cache/ms-playwright` (the browser gstack uses). Both are installed programs, not caches.

## Ubuntu (WSL)

| Item | Value |
|---|---|
| Distribution name | `Ubuntu` |
| Virtual disk location | Read live in the procedure, from the registry key `HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss` (`BasePath`), file `ext4.vhdx` |
| Backup during the procedure | `C:\wsl-backup\ubuntu.tar`, deleted at the end of the procedure |

## One-time Windows settings (applied)

Hibernation off (no `C:\hiberfil.sys`), no `C:\Windows.old`, as checked on 2026-12-15. Reserved storage, CompactOS and the removed-apps list are set by the one-time procedure in [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md).

## Links

- **Uses:** [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-explainer]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-explainer.md) (how it works); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md) (procedures); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-learnings]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-learnings.md) (what holds).
- **Topics:** hosting.
