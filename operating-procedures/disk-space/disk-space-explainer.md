---
title: "disk-space-explainer"
updated: "2026-12-28"
doc-id: "mb-e01ae89b"
type: procedure
tags: ["hosting"]
aliases: ["mb-e01ae89b"]
---
# Disk Space — Explainer

How drive C: of the developer's PC is kept with enough free space. The values are in [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-config]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-config.md); the procedures in [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md); what the set-up has taught in [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-learnings]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-learnings.md).

## What it is

Drive C: holds Windows, the Mybizz folders and Ubuntu, which runs inside WSL as one large virtual disk file (`ext4.vhdx`). Space on C: is kept free in three ways: cleaning that runs by itself, a warning when free space falls below a limit, and a procedure that Claude runs with the developer when the warning appears.

## How it works

1. **Every day, by itself:** Windows Storage Sense deletes temporary files and Recycle Bin items older than 30 days.
2. **Every week, by itself:** after the weekly backup, `MorningTasks` empties the `pip` and `npm` download caches in Ubuntu.
3. **At every logon:** `MorningTasks` measures the free space on C:. Below the limit, its pop-up shows **HAND TO CLAUDE** with the words to say to Claude.
4. **When warned:** Claude runs the disk space procedure. Claude measures and cleans; the developer runs the few commands that need administrator rights; Claude confirms Ubuntu works and measures again.

## Why it works this way

- **Automate what is safe, hand over what is not.** Cleaning temporary files and download caches cannot damage anything, so it runs unattended. Shrinking the Ubuntu virtual disk needs WSL shut down, administrator rights and a full backup first; a failed shrink can destroy Ubuntu, so it never runs unattended.
- **The virtual disk only grows by itself.** Space freed inside Ubuntu is not returned to Windows until the disk is shrunk, so the warning, not a timer, decides when the shrink is due.
- **The limit gives room to act.** The procedure's backup of Ubuntu needs free space roughly equal to Ubuntu's used size; the limit keeps that space available when the warning appears.

## What has to happen

- Storage Sense stays on, set to run every day.
- When the pop-up shows HAND TO CLAUDE, the developer opens Claude Code and says: "run the disk space procedure".
- A new PC is first set up with the one-time steps in [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md).

## Links

- **Uses:** [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-config]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-config.md) (values); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md) (procedures); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-learnings]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-learnings.md) (what holds).
- **Topics:** hosting.
