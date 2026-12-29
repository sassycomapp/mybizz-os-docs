---
title: "disk-space-reference"
updated: "2026-12-28"
doc-id: "mb-d8283518"
type: procedure
tags: ["hosting"]
aliases: ["mb-d8283518"]
---
# Disk Space — Reference

The procedures for keeping drive C: with enough free space. Values: [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-config]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-config.md). Why: [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-explainer]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-explainer.md). Lessons: [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-learnings]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-learnings.md).

## Rules

1. Never shrink the Ubuntu virtual disk while WSL is running, and never without a current backup.
2. Never use WSL sparse mode (`--set-sparse`).
3. Never remove Windows apps by pattern; only by exact name from the list below.
4. Never delete `~/.cache/huggingface` or `~/.cache/ms-playwright`.
5. Each step names who carries it out. Claude runs every step marked Claude; the developer runs only the steps marked David.

---

## Procedure 1 — The disk space procedure (HAND TO CLAUDE)

**Started by:** the `MorningTasks` pop-up "HAND TO CLAUDE: Disk space low". The developer opens Claude Code and says: **"run the disk space procedure"**.

### Step 1 — Measure (Claude)

```bash
df -h /mnt/c /
du -sh ~/.[!.]* ~/* 2>/dev/null | sort -h | tail -n 12
```

```bash
powershell.exe -NoProfile -Command "Get-ChildItem HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss | Get-ItemProperty | Select-Object DistributionName, BasePath; Get-Item (Join-Path ((Get-ChildItem HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss | Get-ItemProperty | Where-Object DistributionName -eq 'Ubuntu').BasePath) 'ext4.vhdx') | Select-Object FullName, @{n='GB';e={[math]::Round($_.Length/1GB,1)}}"
```

Claude reports to the developer: free space on C:, Ubuntu's used size, the virtual disk's size and path, and the largest folders. If large folders outside Ubuntu explain the shortage, Claude names them and the developer decides what goes; Steps 2 to 7 still run when the virtual disk is more than 10 GB larger than Ubuntu's used size.

### Step 2 — Clean Ubuntu without administrator rights (Claude)

```bash
rm -rf ~/.cache/pip ~/.npm/_cacache
df -h /
```

Claude confirms that C: has more free space than Ubuntu's used size (from Step 1), which the backup in Step 5 needs. If it has not, Claude stops and reports; the backup is not attempted.

### Step 3 — Clean Ubuntu with administrator rights (David, Ubuntu terminal)

```bash
sudo apt clean && sudo apt autoremove --purge -y && sudo journalctl --vacuum-size=50M && sudo fstrim -v /
```

If `fstrim` reports an error, carry on; Step 5 still works.

### Step 4 — Hand-off before WSL is shut down (Claude)

Claude gives the developer the exact Step 5 commands, with the virtual disk path from Step 1 filled in, and says that Claude Code will close when WSL shuts down. The developer saves any open work.

### Step 5 — Back up and shrink Ubuntu (David, PowerShell (Admin))

Right-click the Start button, choose **Terminal (Admin)**, accept the prompt, then run:

```powershell
wsl --shutdown
New-Item -ItemType Directory -Force C:\wsl-backup
wsl --export Ubuntu C:\wsl-backup\ubuntu.tar
Get-Item C:\wsl-backup\ubuntu.tar | Select-Object @{n='GB';e={[math]::Round($_.Length/1GB,1)}}
```

The backup takes about 10 to 20 minutes. When it shows its size in GB, run:

```powershell
wsl --shutdown
diskpart
```

Inside diskpart, one line at a time (the path is the one Claude gave in Step 4):

```
select vdisk file="<VHDX_PATH>"
attach vdisk readonly
compact vdisk
detach vdisk
exit
```

### Step 6 — Resume (David, then Claude)

The developer opens Claude Code and says: **"continue the disk space procedure at Step 6"**. Claude then confirms Ubuntu works:

```bash
df -h / && ls ~ && gbrain --version
```

If any of these fails, Claude stops: the backup stays, and Claude restores Ubuntu from it only with the developer's approval.

### Step 7 — Remove the backup and measure again (Claude)

Only after Step 6 succeeds:

```bash
rm -rf /mnt/c/wsl-backup && df -h /mnt/c
```

Claude reports the free space before and after. If C: is still below the warning limit, Claude lists the largest folders on C: for the developer to decide on.

---

## Procedure 2 — One-time set-up of a new PC

Run once, in order, on a new PC. Each switch stays set.

### Step 1 — Storage Sense (David, Windows Settings)

Settings > System > Storage > Storage Sense: switch it on. Set "Run Storage Sense" to **Every day**, "Delete files in my recycle bin" to **30 days**, and "Delete files in my Downloads folder" to **Never**.

### Step 2 — Hibernation, reserved storage, old updates and compression (David, PowerShell (Admin))

```powershell
powercfg /hibernate off
Set-WindowsReservedStorageState -State Disabled
Dism.exe /Online /Cleanup-Image /StartComponentCleanup /ResetBase
compact /CompactOS:always
```

Hibernation off also turns off Fast Startup. The update clean-up takes 10 to 30 minutes and can look stuck; leave it to finish. If reserved storage reports that it is in use, install the pending Windows update, restart and run that line again.

### Step 3 — Remove unwanted apps by exact name (David, PowerShell (Admin))

```powershell
$apps = @("Microsoft.Copilot","Microsoft.BingNews","Microsoft.BingWeather","Microsoft.GamingApp","Microsoft.XboxGamingOverlay","Microsoft.XboxSpeechToTextOverlay","Microsoft.GetHelp","Microsoft.Getstarted","Microsoft.MicrosoftSolitaireCollection","Microsoft.WindowsFeedbackHub","Microsoft.MicrosoftOfficeHub","Microsoft.PowerAutomateDesktop","Microsoft.Windows.DevHome","Microsoft.549981C3F5F10","Clipchamp.Clipchamp")
foreach ($a in $apps) { Get-AppxPackage -Name $a | Remove-AppxPackage }
```

---

## Checks

| Check | Method | Run by |
|---|---|---|
| Free space on C: | `df -h /mnt/c`, or the `disk-space` line of `morning-tasks.log` | Claude |
| Weekly cache clean ran | `cache-clean OK` in `morning-tasks.log` | Claude |
| Storage Sense on, every day | Windows Settings > System > Storage > Storage Sense | David |

## Links

- **Uses:** [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-config]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-config.md) (values); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-explainer]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-explainer.md) (how it works); [[[mybizz-os-docs:operating-procedures/disk-space/disk-space-learnings]]](C:/mybizz/mybizz-os-docs/operating-procedures/disk-space/disk-space-learnings.md) (what holds).
- **Topics:** hosting.
