---
title: "mybizz-git-google-drive-sync-explainer"
doc-id: "mb-41256f8f"
updated: "2026-12-10"
---
# MyBizz Git & Google Drive Synchronization System

> **System Architecture & Operations Manual**  
> **Entry Command:** `bash /mnt/c/mybizz/scripts/commit-all.sh`  
> **Environment:** Windows 11 + WSL2 (`dev-p@dev-p`)  
> **Last Updated:** 2026-12-09

---

## 1. Executive Overview — What the System Does

The MyBizz synchronization pipeline unifies multi-repository Git version control and Google Drive cloud mirroring into a single terminal command. Instead of manually committing changes across 18 local repositories and separately uploading working files to Google Drive, running `commit-all.sh` executes four sequential phases automatically:

| Phase | Stage | Action & Responsibility |
| :--- | :--- | :--- |
| **Phase 1** | **Upkeep & Prep** | Runs repository hygiene checks and pre-commit housekeeping tasks across local workspaces. |
| **Phase 2** | **Local Git Commits** | Iterates through all 18 local Git repositories, stages modified files, and records timestamped commits. |
| **Phase 3** | **Google Drive Sync** | Invokes 5 Python wrapper scripts powered by `gdrive_sync_core.py` to mirror files to Google Drive. |
| **Phase 4** | **Remote Git Push** | Pushes committed branches across configured remote repositories and prints a final status summary. |

During **Phase 3 (Google Drive Sync)**, the Python engine performs three core operations for each target folder:

* **Incremental Change Detection:** Computes a `SHA-256` cryptographic hash for every eligible local file and compares it against the last recorded hash in a local JSON manifest (`state_*.json`). Unchanged files are skipped immediately without making Google Drive API calls.
* **Format Conversion & Upload:** Uploads new or modified files via the Google Drive v3 API, converting text, Markdown, and Word documents into native **Google Docs** and spreadsheets into **Google Sheets** (or uploading as raw text/binary where configured).
* **Bidirectional Deletion Mirroring (Pruning):** Compares the current local directory tree against `seen_files` and `seen_dirs` in the state manifest. Any file or subfolder deleted or moved locally is automatically trashed/pruned from Google Drive so remote folders never accumulate stale duplicates.

---

## 2. File Locations & Directory Architecture

The system spans two filesystems: the **Windows NTFS filesystem** (mounted under `/mnt/c/` in WSL2, where your repositories and working documents live) and the **WSL2 Linux ext4 filesystem** (under `/home/dev-p/gdrive_sync/`, where the Python sync engine, OAuth credentials, and state manifests live for fast native I/O).

| Component | WSL2 Path (Windows Path) | Role & Responsibility |
| :--- | :--- | :--- |
| **Orchestrator Script** | `/mnt/c/mybizz/scripts/commit-all.sh`<br>(`C:\mybizz\scripts\commit-all.sh`) | Master Bash entry point that runs upkeep, Git commits, all 5 Drive sync wrappers, and Git pushes. |
| **Core Sync Engine** | `/home/dev-p/gdrive_sync/gdrive_sync_core.py`<br>(`\\wsl.localhost\Ubuntu\home\dev-p\gdrive_sync\gdrive_sync_core.py`) | Shared Python engine handling `os.walk` traversal, filtering, SHA-256 hashing, Drive API uploads, retries, and remote pruning. |
| **Engine Backup** | `/home/dev-p/gdrive_sync/gdrive_sync_core.py.bak` | Snapshot backup created prior to applying the `~$` Office lock-file filter patch. |
| **Sync Wrapper Scripts** | `/home/dev-p/gdrive_sync/sync_*.py`<br>(e.g., `sync_mybizz.py`, `sync_pdlf.py`, etc.) | Five lightweight scripts defining source roots, target Drive folder IDs, state filenames, and conversion modes. |
| **State Manifests** | `/home/dev-p/gdrive_sync/state_*.json` | JSON databases storing `folders` (relative path → Drive folder ID) and `files` (relative path → `sha256` + `drive_id`). |
| **OAuth Credentials** | `/home/dev-p/gdrive_sync/credentials.json` & `token.json` | Google Cloud OAuth client secrets and auto-refreshing user access/refresh tokens for Drive API v3. |
| **Synced Source Roots** | `/mnt/c/data-mybizz-mgt`, `/mnt/c/mybizz`, `/mnt/c/dev`, plus `pdlf` & `pdlf_backups` | The five local Windows directory trees mirrored to corresponding top-level folders in Google Drive. |

> **Why the Python Engine Lives in `/home/dev-p/` Instead of `/mnt/c/`**  
> WSL2 translates Linux file operations on `/mnt/c/` through the 9P filesystem protocol, which is slower for frequent small reads and writes. Keeping `gdrive_sync_core.py`, Python virtual environment packages, and `state_*.json` inside the native Linux filesystem (`/home/dev-p/gdrive_sync/`) ensures rapid JSON state serialization and avoids Windows file-locking conflicts during manifest updates.

---

## 3. Internal Mechanics of `gdrive_sync_core.py`

Understanding the exact execution order inside `gdrive_sync_core.py` makes diagnosing any future sync error straightforward:

1. **Directory Traversal (`os.walk`):** Walks `source_root` top-down. Subdirectories listed in `EXCLUDE_DIRS` (such as `.git`, `node_modules`, `.venv`, `__pycache__`) are pruned from `dirnames[:]` in-place so the walker never descends into them.
2. **Folder Mapping:** For each visited directory (`rel_dir`), checks `state["folders"]`. If the folder does not yet exist on Drive, calls `get_or_create_folder()` under its parent Drive ID and immediately persists the state file.
3. **Filename & Extension Filtering:** Inside `for fname in filenames:`, files are screened in strict order before touching the network:
   * Skips Microsoft Office temporary lock files starting with `~$`.
   * Splits the file extension via `os.path.splitext(fname)` and skips anything not in `ALLOWED_EXTS` (which permits 49 code, config, markdown, and Office extensions such as `.md`, `.docx`, `.xlsx`, `.py`, `.json`, `.sql`, `.sh`, etc.).
   * Skips zero-byte empty files (`os.path.getsize(local_file) == 0`), as Google Drive rejects empty content conversions.
4. **Hash Comparison & Upload:** Computes `compute_sha256(local_file)`. If `prev_entry["sha256"] == file_hash`, increments `stats["skipped"]`. Otherwise, calls `get_upload_spec(fname)` to determine the target MIME type (e.g., converting `.docx` or `.md` to `application/vnd.google-apps.document`) and creates or updates the file via `execute_with_retry()`.
5. **Checkpoint Saving:** Every 25 uploaded/updated files (`total_done % 25 == 0`), saves `state_*.json` to disk so an interrupted sync does not have to re-upload already completed files.
6. **Post-Walk Pruning:** Iterates over all keys in `state["files"]` and `state["folders"]` that were not encountered in `seen_files` or `seen_dirs`, deletes them from Google Drive, and removes their entries from the state JSON.

---

## 4. Edge Cases, Failure Modes & How to Fix Them

| Edge Case / Error | Root Cause | Resolution & Prevention |
| :--- | :--- | :--- |
| **1. Office Lock Files (`~$*.docx` / `~$*.xlsx`)** *(Solved)* | Microsoft Word/Excel creates a hidden ~162-byte binary lock file (e.g., `~$sponse 1.docx`) while a document is open (or leaves it behind after a crash). Because it ends in `.docx`, it passes `ALLOWED_EXTS`, causing Drive API to fail with `HttpError 400: conversionUnsupportedConversionPath`. | **Prevention (Applied):** `if fname.startswith('~$'): continue` in `gdrive_sync_core.py` skips all Office lock files.<br>**Manual Cleanup:** Close Word/Excel and run:<br>`rm -f "/mnt/c/data-mybizz-mgt/desktop/~\$*"` |
| **2. Oversized Text / Markdown Files** | Google Docs enforces a strict size/character limit when converting plain text, JSON, or Markdown files into native Google Docs format, returning a `400 Bad Request` on very large logs or data dumps. | `gdrive_sync_core.py` catches conversion errors on large text-based files and falls back to uploading them as raw un-converted text/binary files on Drive while recording their Drive ID in state. |
| **3. Zero-Byte Empty Files** | Newly touched placeholder files (`0 bytes`) match `ALLOWED_EXTS` (e.g., empty `__init__.py` or `.gitkeep`), but Google Drive's conversion endpoint rejects 0-byte uploads. | Handled automatically via `if os.path.getsize(local_file) == 0: continue`. If you need an empty marker file synced, add a single comment line to it. |
| **4. Google Drive API Rate Limits & Transient 5xx Errors** | Rapidly uploading or pruning dozens of files in parallel bursts can trigger HTTP `403 rateLimitExceeded`, `429`, or `500/502/503/504` responses. | `execute_with_retry(request, max_retries=8)` applies exponential backoff with jitter: `min((2 ** attempt) + random.uniform(0.3, 1.5), 60.0)` seconds. Simply re-run `commit-all.sh` if a transient outage exhausts all 8 retries. |
| **5. Expired or Revoked OAuth `token.json`** | If Google Cloud OAuth consent is in "Testing" mode (tokens expire every 7 days) or permissions change, Drive API calls fail with `RefreshError: invalid_grant`. | Delete the expired token and re-authenticate interactively in WSL:<br>`rm /home/dev-p/gdrive_sync/token.json`<br>Then run one sync script manually to complete the browser OAuth prompt. |
| **6. Stale State / Manual Edits on Google Drive** | If a file or folder is manually deleted directly inside the Google Drive web UI, `state_*.json` still holds the old `drive_id`, causing `HttpError 404: File not found` during updates. | Remove the single stale key from the corresponding `state_*.json` file (or delete that folder's `state_*.json` to trigger a clean rebuild) and re-run `commit-all.sh`. |
| **7. Slow WSL2 Directory Searches on `/mnt/c`** | Running broad `find /mnt/c ...` commands traverses huge Windows system directories and `.git` trees over the 9P bridge, causing apparent terminal hangs. | Always scope searches with `-maxdepth 3` or target `/home/dev-p/gdrive_sync` directly rather than scanning the entire `/mnt/c` mount. |

---

## 5. Quick Operational Reference

> **Golden Rule Before Modifying `gdrive_sync_core.py`**  
> Because `gdrive_sync_core.py` is shared across all 5 folder syncs (`pdlf_backups`, `pdlf`, `data_mybizz_mgt`, `dev`, `mybizz`), always create a timestamped backup before editing and verify syntax with `python3 -m py_compile` before running `commit-all.sh`.

```bash
# 1. Run full Git commit + Google Drive sync + Git push pipeline
bash /mnt/c/mybizz/scripts/commit-all.sh

# 2. Run a single folder sync in isolation (example: data_mybizz_mgt)
python3 /home/dev-p/gdrive_sync/sync_data_mybizz_mgt.py

# 3. Verify Python syntax of core engine after any manual edit
python3 -m py_compile /home/dev-p/gdrive_sync/gdrive_sync_core.py

# 4. Inspect all sync scripts and state manifests in WSL
ls -lh /home/dev-p/gdrive_sync/
```
