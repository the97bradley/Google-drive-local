# Agent Context — Google-drive-local

> **Read this first.** Running handoff for agents. Keep it current so the next agent can pick up without re-discovering the repo.

## How to use this file

1. **Start of session:** Read this file end-to-end before exploring or changing code.
2. **During work:** Update status, decisions, and the session log when something material changes (new capability, blocker, decision, path rename).
3. **End of session / before handoff:** Refresh **Current status**, **Next up**, and append a short **Session log** entry. Prefer facts over narrative.
4. **Do not** dump full transcripts here. Link PRs/commits and summarize outcomes.

---

## Project goal

Local redundancy for Google Drive: minimize Drive storage by pulling large files off Drive onto a NAS (local copies; Drive footprint reduced).

Repo: `the97bradley/Google-drive-local`  
Default branch: `main`

## Current status

**Phase:** Greenfield — repo bootstrapped only.

| Item | State |
|------|--------|
| Code / tooling | None yet (README + this context file) |
| Google Drive API / auth | Not started |
| NAS sync / storage layout | Not designed |
| Size thresholds / “large file” rules | Not defined |
| CI / deploy | Not set up |

**Last updated:** 2026-08-15  
**Last agent focus:** Created this running agent context file.

## Done

- [x] Initial repo + README stating project intent
- [x] `AGENT_CONTEXT.md` (this file) for agent continuity

## Next up

Priority order for the next agent (adjust if the user directs otherwise):

1. Clarify requirements with / from the user if needed: NAS path conventions, what “large” means, whether originals stay on Drive as stubs/links or are deleted, conflict/version policy.
2. Propose architecture (sync direction, auth to Google, local inventory, dry-run vs apply).
3. Scaffold project (language/runtime, config, secrets handling, README usage).
4. Implement MVP: list Drive files → identify large candidates → download to NAS → free Drive space (or replace with shortcuts) per agreed policy.

## Blockers / open questions

- NAS mount path and environment (where agents/machines will run).
- Auth model for Google Drive (OAuth user vs service account; which Drive scopes).
- Whether to leave Drive placeholders (Google Drive shortcuts / “store only on computer”-style) or hard-delete after local copy.
- Preferred stack (Python, Node, shell+rclone, etc.) — **not chosen yet**.

## Decisions log

| Date | Decision | Why |
|------|----------|-----|
| 2026-08-15 | Keep a single running `AGENT_CONTEXT.md` at repo root | Cheap handoff; discoverable; no tooling dependency |

## Key paths

| Path | Role |
|------|------|
| `README.md` | Human-facing one-liner for the project |
| `AGENT_CONTEXT.md` | This file — agent handoff / continuity |

## Commands / env notes

- No install, build, or test commands yet.
- Working tree is effectively empty aside from docs.

## Session log

### 2026-08-15 — Agent context bootstrap

- Inspected repo: only `README.md` (“Local redundancy for Google Drive… large files… onto NAS”).
- Added `AGENT_CONTEXT.md` as the running pickup file for future agents.
- No application code or stack chosen yet.
