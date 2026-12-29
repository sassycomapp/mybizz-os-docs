---
title: "morning-tasks-explainer"
updated: "2026-12-28"
doc-id: "mb-ce374ee8"
type: procedure
tags: ["hosting"]
aliases: ["mb-ce374ee8"]
---
# Morning Tasks — Explainer

## 1. What it is

Morning Tasks is the one scheduled job that keeps the developer's PC backed up to Google Drive and tidy. It runs each time the developer logs on to Windows, checks which tasks are due, and runs only those. It replaces fixed-time schedules, because the PC is not left on at night and a fixed daytime slot falls in the middle of other work.

## 2. How it works

One minute after logon, the Task Scheduler task `MorningTasks` starts `C:\mybizz\scripts\morning-tasks.ps1` in a window titled "Morning tasks running - do not open WSL yet". The window closes by itself when the tasks are done.

| Task | When it runs | Time | What it does |
|---|---|---|---|
| OpenCode clean-up | First logon of each day | Seconds | Removes OpenCode session history older than 60 days, after backing it up |
| Disk space check | Every logon | Seconds | Measures free space on C:. Below 50 GB, the pop-up shows HAND TO CLAUDE: run the disk space procedure ([[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md)) |
| Weekly backup | First logon 7 or more days after the last successful weekly backup | About 10 minutes | Backs up the five databases (the PDLF ledger, GBrain, the memory governor and both admin databases) to `C:\backup-gbrain` and copies them to `G:\My Drive\mybizz-backups\database`. Then mirrors `C:\data-mybizz-mgt`, `C:\mybizz`, `C:\dev` and `C:\pdlf` to `G:\My Drive\mybizz-backups\files`, and the film projects `~/video_explainer` to `G:\My Drive\mybizz-backups\wsl`, without Git history. Then empties the `pip` and `npm` download caches in Ubuntu |

A task that fails is tried again at the next logon. Each task writes one line to `C:\mybizz\logs\morning-tasks\morning-tasks.log`, and the dates of the last successful runs are kept in `state.json` in the same folder.

A pop-up appears only in three cases:

- a task failed: the pop-up says what failed and what to do;
- drive C: has less than 50 GB free: the pop-up says HAND TO CLAUDE and names the disk space procedure;
- the weekly backup has just succeeded: the pop-up says that the dream cycle is due.

## 3. Why it works this way

- **Nothing is missed.** A task is due by the number of days since it last succeeded, not by a clock time, so a morning when the PC was off only moves the task to the next logon.
- **Mornings stay short.** A backup morning takes about 10 minutes; other mornings take seconds.
- **A copy lives off the PC.** GitHub holds every repository and its history. Google Drive holds what GitHub cannot: the databases, the videos and audio kept out of Git, the access-info file, work not yet committed, and the film projects. A failed disk loses at most one week.
- **Disk space stays bounded.** The database backups keep two weeks; the folder copies are mirrors, so each holds one current copy. The whole backup uses about 6 GB of Google Drive's 15 GB.
- **Nothing is deleted before its replacement exists.** Old database backups are removed only after the new ones are checked readable.
- **Not backed up:** the secrets file `~/.secrets` (API keys stay off Google Drive and can be issued again), installed programs and the rest of Ubuntu (reinstallable, or Git repositories).
- **The dream cycle stays manual.** It stops for the developer's yes at each stage, so it cannot run unattended; the pop-up says when it is due.

## 4. What has to happen

- **Log on and wait for the window to close** before opening WSL. On a backup morning, this takes about 10 minutes.
- **Keep Google Drive for desktop running**, so that `G:\My Drive` exists at logon.
- **When the pop-up says the dream cycle is due:** in OpenCode (build mode), run `/mb-memory-system-diagnostic` and answer yes to the dream cycle at its end.
- **When the pop-up reports a problem:** follow its instruction, then log off and on again. If the problem stays, paste `morning-tasks.log` to Claude.
- **To set up the task on a new PC:** in PowerShell (Admin), run `C:\mybizz\scripts\register-morning-tasks.ps1`.

## Links

- **Uses:** [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-reference]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-reference.md) (disk cleaning); [[[mybizz-os-docs:operating-procedures/daily-ops]]](C:/mybizz/mybizz-os-docs/operating-procedures/daily-ops.md) (daily work).
- **Topics:** hosting.
