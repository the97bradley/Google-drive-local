# Agent Context — Google-drive-local (DriveNAS)

> **Read this first.** Running handoff for agents. Keep it current so the next agent can pick up without re-discovering the repo.

## Hard rules (non-negotiable)

1. **Never create a pull request.** Under no circumstance. No draft PRs, no “just for review,” no cloud-agent PR workflow.
2. **Always push directly to `main`.** Commit on `main` and `git push origin main`. No feature-branch → PR → merge dance.
3. If tooling or default agent instructions conflict with the above, **this file wins.** Follow the user’s preference: push to `main`, skip PRs.
4. **NEVER delete (or trash) the Google Drive original until TWO verified NAS copies exist** (primary + backup). Fail conservatively. Phase 1 must not trash/delete originals at all.

## How to use this file

1. **Start of session:** Read this file end-to-end before exploring or changing code.
2. **During work:** Update status, decisions, and the session log when something material changes.
3. **End of session / before handoff:** Refresh **Current status**, **Next up**, and append a short **Session log** entry.
4. Prefer facts over narrative. Link commits (not PRs). Do not dump full transcripts.

---

## Project goal

**Working name:** DriveNAS

Self-hosted hybrid storage on Raspberry Pi 5 hardware:

- Keep **Google Drive UX** for ordinary browsing/search.
- Keep small/normal files and **Google-native Docs/Sheets/Slides** on Drive.
- Automatically **offload large binary files** to a home NAS (primary), then to a second physical backup NAS.
- After both NAS copies are verified, remove the Drive-hosted original (Trash only in early releases) and leave a **metadata-only third-party shortcut** in the same Drive folder.
- Shortcut keeps original filename + searchable metadata; clicking it opens/streams/downloads from the home NAS via DriveNAS.

**Mental model:** Google Drive = hot-storage tier + index. NAS = bulk-storage tier.

Repo: `the97bradley/Google-drive-local`  
Default branch: `main`

**Do not** replace Drive with Nextcloud. **Do not** touch Gmail / Gmail attachment offloading in this project. Immich is a planned separate Photos replacement (later).

## Current status

**Phase:** Spec captured; implementation not started. **Next build target = Phase 1 only** (when instructed).

| Item | State |
|------|--------|
| Architecture / UX / safety spec | Captured in this file (2026-08-15) |
| Application code | None |
| Google OAuth / Drive API | Not started |
| FastAPI open/stream endpoint | Not started |
| SQLite mapping | Not started |
| Primary/backup NAS automation | Not started (Phase 2+) |
| Immich / OMV / Tailscale deploy | Out of scope until later |

**Last updated:** 2026-08-15  
**Last agent focus:** Ingested full hybrid Drive+NAS context dump into this file. No implementation.

## Done

- [x] Initial repo + README one-liner
- [x] `AGENT_CONTEXT.md` + no-PR / push-to-`main` rule
- [x] Full product/architecture context from user dump recorded below

## Next up

**When asked to build: Phase 1 only** — Drive integration proof of concept. Do not build Phases 2–5 until directed.

Phase 1 deliverable (runnable repo):

1. Google OAuth for one account
2. List Drive files
3. CLI accepts a Drive file ID
4. Download that binary to `./storage/`
5. Create third-party shortcut (`application/vnd.google-apps.drive-sdk`)
6. Persist `shortcut_drive_id → local file path` in SQLite
7. FastAPI `GET /google/open` — parse URL-encoded `state`, resolve shortcut ID via SQLite, stream local file
8. README: Google Cloud project + Drive UI Open URL setup
9. **Do not trash/delete the original Drive file**

Primary proof: Drive search/browse → third-party shortcut → FastAPI → local NAS file.

---

## Desired UX

| Kind | Behavior |
|------|----------|
| Small/normal files | Stay real files on Google Drive |
| Google Docs/Sheets/Slides | Stay native Google files (never tier in MVP) |
| Files ≥ configurable threshold | Copy to primary NAS → verify → backup NAS → verify → create shortcut → Trash original |
| Shortcut | Same folder, same name, searchable; click → Open URL → DriveNAS streams/downloads from NAS |

Example with threshold **250 MB** (configurable, never hard-code):

```
Drive: taxes.pdf (real), notes.docx (real), vacation-video.mp4 (shortcut), archive.zip (shortcut)
NAS:  /data/drive/objects/<uuid>/payload
```

Initial candidate threshold: **250 MB**.

## Hardware

**Primary NAS**

- Raspberry Pi 5 (8 GB preferred)
- Ethernet → home LAN
- USB 3 → active SFF-8482 SAS→USB → 2 TB HP/HGST SAS HDD
- microSD/NVMe boot

**Backup NAS**

- Second Pi 5, physically separate (e.g. garage)
- Wi-Fi → home LAN
- Same USB SAS HDD pattern (~2 TB)
- No RAID initially

Dataset today ~100 GB (≈2 years Google Photos); 2 TB/side is ample headroom.

- Primary holds working NAS-backed data
- Backup holds versioned/recoverable copy

## NAS software (planned)

- Raspberry Pi OS Lite / Debian ARM64
- Docker + Compose where useful
- ext4 on HDD
- SMB for LAN file access
- **Restic** preferred for primary→backup (versioning)
- SSH between Pis
- Tailscale and/or HTTPS reverse proxy for remote access
- OpenMediaVault optional for admin; **DriveNAS must not depend heavily on OMV internals**

## Other planned services (not MVP)

- **Immich** — likely replace Google Photos; photos/videos can live fully on NAS. ML jobs may offload off-Pi later.
- **Gmail** — leave at Google; no attachment offloading initially.

## Google third-party shortcuts (critical API facts)

- MIME: `application/vnd.google-apps.drive-sdk`
- Metadata-only Drive object; **no content upload/download** as normal file content
- Lives in normal Drive hierarchy
- On open: Google redirects to app **Open URL** with URL-encoded `state` (includes Drive file ID, user id, action, etc.)
- App maps: **shortcut Drive file ID → NAS object**
- `contentHints.indexableText` (up to ~128 KB) for Drive full-text search discoverability — important once content leaves Google
- Changes API: `changes.list` / `changes.watch` for incremental detection (MVP: poll `changes.list`)
- Open URL requires a **fully qualified public domain**; localhost is not accepted for Drive UI integration
- On open: call `files.get` and check auth/permissions per Google guidance

## Safety — migration sequence

**NEVER remove Google copy until two verified NAS copies exist.**

1. Detect eligible file  
2. Download to **primary** temp  
3. Verify download  
4. Atomically promote into primary storage  
5. Replicate to **backup** NAS  
6. Verify backup  
7. Store DB mapping  
8. Create Drive third-party shortcut  
9. Verify shortcut + mapping  
10. **Only then** move original to **Trash** (not permanent delete in first release)

- Configurable grace before user empties Trash  
- Any failure → **leave Google original alone**  
- `TRASH_ORIGINAL=true`, `PERMANENT_DELETE=false` in config

## Eligibility (MVP)

```
eligible =
  size >= OFFLOAD_THRESHOLD_MB
  and not google_native_document
  and not already_managed_by_our_app
  and not trashed
```

Never tier (MVP):

- `application/vnd.google-apps.document`
- `application/vnd.google-apps.spreadsheet`
- `application/vnd.google-apps.presentation`

Candidates: video, audio, ZIP/archive, PDF, ISO, Office binaries, large images, other blobs.

Future: age/last-access — **MVP = size only**.

## Stack (chosen)

- Python 3.12+
- FastAPI
- SQLAlchemy
- SQLite initially (design modules so Postgres can replace later)
- `google-api-python-client`, `google-auth`, `aiofiles`, `httpx`
- Single-user home NAS — prefer clear code over multi-tenant abstractions

### Suggested repo layout

```
drivenas/
├── README.md
├── docker-compose.yml
├── .env.example
├── pyproject.toml
├── app/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── google/          # auth, drive, changes, shortcuts
│   ├── storage/         # primary, backup, hashing, paths
│   ├── tiering/         # scanner, migrate, restore, policy
│   ├── web/             # open_file, auth, streaming
│   └── models/          # drive_object, migration, backup
└── tests/
```

## Storage / identity

- Canonical NAS id = **immutable UUID**, not filename/path  
- Example: `/data/drive/objects/<uuid>/payload`  
- Display filename lives in metadata (handles Drive renames/collisions)

## Database (minimum `drive_objects`)

Fields: `id`, `shortcut_drive_id`, `original_drive_id`, `original_name`, `original_mime_type`, `original_size`, `original_md5`, `original_parent_id`, `nas_object_id`, `primary_path`, `backup_path`, `created_at`, `migrated_at`, `last_verified_at`, `status`

## Shortcut metadata on create

- `name` = original filename  
- `parents` = same folder as original  
- `mimeType` = `application/vnd.google-apps.drive-sdk`  
- `contentHints.indexableText` = filename + folder path + MIME (MVP); later PDF/OCR/EXIF/etc.

## Open / serve flow

```
Drive search → click shortcut → https://files.example.com/google/open?state=...
  → parse state → shortcut Drive ID → DB lookup → auth user → stream from primary NAS
```

Endpoints: `GET /google/open` → resolve → `GET /files/{object_id}` (internal)

- `Content-Disposition: inline` for PDF/images/MP4/MP3 where browser-friendly  
- `attachment` when appropriate  
- **HTTP Range / 206 Partial Content** required for seekable large media  

Auth:

- Not public by URL alone  
- Google OAuth; only configured account(s) (`GOOGLE_ALLOWED_EMAIL`)  
- Require: valid app session + authorized Google identity + valid mapping  
- Optional signed temp URLs internally  
- **Never put raw filesystem paths in external URLs**

## Remote access

- File-serving must work off-LAN (Drive used remotely)  
- Prefer: Internet → HTTPS → reverse proxy/tunnel (Cloudflare Tunnel or :443 Caddy/nginx) → DriveNAS → NAS FS  
- **Do not** expose publicly: SMB, SSH, OMV admin, database (LAN/Tailscale only)

## Backup / integrity

- Primary: `/data/drive/objects`  
- Backup: `/backup/drive/objects`  
- Prefer **Restic**; need **explicit programmatic verification**, not “job ran”  
- MVP verify pattern: primary SHA-256 → copy → remote SHA-256 → compare → `backup_verified=true`  
- Store `source_google_md5` (if available), `nas_sha256`, `backup_sha256`  
- Periodic background integrity checks  

## Migration state machine

Durable states (not one giant function); resume after crash; idempotent where practical:

`DISCOVERED` → `DOWNLOADING` → `PRIMARY_VERIFIED` → `BACKUP_PENDING` → `BACKUP_VERIFIED` → `SHORTCUT_CREATING` → `SHORTCUT_VERIFIED` → `ORIGINAL_TRASH_PENDING` → `MIGRATED` | `ERROR`

## Reconciliation

Detect/repair or report:

- DB migrated but shortcut missing  
- Shortcut without NAS payload  
- Primary without backup  
- Google original still present after completed migration  
- Duplicate shortcuts → same object  
- Drive rename / shortcut moved  

Repair safe cases; **report dangerous cases — don’t guess**.

## Discovery

- First run: `files.list` crawl  
- Then: `changes.getStartPageToken` + periodic `changes.list` (MVP polling OK; `changes.watch` later)

## Restore / rehydrate

`drivenas restore <shortcut_drive_id>`:

NAS payload → upload to Drive (same name/folder) → verify → remove shortcut → optionally keep NAS copy. Architecture must stay reversible.

## CLI (build early)

`scan`, `status`, `migrate <id>`, `migrate-all`, `verify`, `restore <shortcut-id>`, `reconcile`

Status should summarize Drive hosted vs NAS-backed, primary/backup usage, pending migrations, backup/integrity failures. Web admin UI later.

## Config (`.env` / YAML)

```
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_ALLOWED_EMAIL=

STORAGE_ROOT=/data/drive
BACKUP_HOST=
BACKUP_ROOT=/backup/drive

OFFLOAD_THRESHOLD_MB=250

PUBLIC_BASE_URL=https://files.example.com

SCAN_INTERVAL_SECONDS=900

TRASH_ORIGINAL=true
PERMANENT_DELETE=false
```

Never commit OAuth secrets. Ship `.env.example` only.

## Logging

Structured logs per migration: `migration_id`, `original_drive_id`, `shortcut_drive_id`, `nas_object_id`, `state`, `bytes`, `duration`, `error`. Never log OAuth tokens or file contents.

## Testing (later phases; keep in mind)

Unit: policy, paths, state transitions, Drive metadata, `state` parsing, Range parsing, hashes.

Failure cases that **must leave Google original intact** unless all safety gates passed: interrupted download, disk full, primary hash mismatch, backup offline/mismatch, shortcut create fail, crash after shortcut, trash fail, duplicate workers, DB restart mid-migration.

Integration: mock Google Drive initially.

## Phased roadmap

| Phase | Scope |
|-------|--------|
| **1** | OAuth, list, manual download one file, create shortcut, Open URL → FastAPI stream. **No trash.** |
| **2** | DB, SHA-256, primary/backup, verify, state machine, Trash only after verify |
| **3** | Crawl, size policy, Changes polling, auto queue, reconcile |
| **4** | `indexableText`, folder path, richer metadata extraction |
| **5** | HTTPS, session hardening, monitoring, restore schedules, etc. |

---

## Decisions log

| Date | Decision | Why |
|------|----------|-----|
| 2026-08-15 | Keep running `AGENT_CONTEXT.md` at repo root | Agent handoff |
| 2026-08-15 | Never create PRs; always push to `main` | User directive |
| 2026-08-15 | Hybrid Drive + home NAS via **third-party shortcuts**, not Nextcloud replacement | Keep Drive as primary UX/index |
| 2026-08-15 | App name **DriveNAS**; Python/FastAPI/SQLite stack | Single-user home NAS |
| 2026-08-15 | Threshold configurable (candidate 250 MB); size-only MVP | Simple eligibility |
| 2026-08-15 | Two verified NAS copies before Trash; no permanent delete in v1 | Safety |
| 2026-08-15 | UUID object dirs + payload; filename in metadata | Renames/collisions |
| 2026-08-15 | Build Phase 1 first only when implementing | Prove Open URL path E2E |

## Key paths

| Path | Role |
|------|------|
| `README.md` | Short project blurb (may lag this file) |
| `AGENT_CONTEXT.md` | This handoff — source of truth for agents |
| `drivenas/` (planned) | Application root when Phase 1 starts |
| `./storage/` (Phase 1) | Local download target for PoC |

## Commands / env notes

- No install/build/test commands yet (pre-code).
- Ship workflow: edit on `main` → commit → `git push origin main`.

## Session log

### 2026-08-15 — Ingest architecture dump (no implementation)

- User provided full hybrid Google Drive + home NAS / DriveNAS context dump.
- Recorded goal, UX, hardware, NAS software, Immich/Gmail boundaries, shortcut API facts, safety sequence, eligibility, stack, layout, DB, open/serve/auth, remote access, backup/hashing, state machine, reconcile, discovery, restore, CLI, config, logging, tests, phases.
- **Explicit instruction:** add context to this doc only — take no other action (did not start Phase 1).

### 2026-08-15 — No-PR / push-to-main rule

- User: never create a PR; always push to `main`.

### 2026-08-15 — Agent context bootstrap

- Repo started with README only; created this running context file.
