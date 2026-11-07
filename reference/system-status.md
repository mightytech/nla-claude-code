# System Status

Current state of nla-claude-code.

**Last updated:** 2026-11-07

## Tasks

| Task | Status | Notes |
|------|--------|-------|
| Setup Project | Active | First-time code project setup — scan, import, deposit |
| Manage Project | Active | Ongoing convention refinement and friction processing |

## Skills

| Skill | Status | Notes |
|-------|--------|-------|
| `/startup` | Active | Framework thin wrapper |
| `/maintain` | Active | Framework thin wrapper |
| `/friction-log` | Active | Framework thin wrapper |
| `/validate` | Active | Framework thin wrapper |
| `/preferences` | Active | Framework thin wrapper |
| `/install` | Active | Framework thin wrapper |
| `/update` | Active | Framework thin wrapper |
| `/check-updates` | Active | Framework thin wrapper |
| `/think` | Active | Framework thin wrapper |
| `/debrief` | Active | Framework thin wrapper |
| `/close` | Active | Framework thin wrapper |
| `/session-checkpoint` | Active | Framework thin wrapper |
| `/guide` | Active | Framework thin wrapper |
| `/export` | Active | Framework thin wrapper |
| `/setup-project` | Active | Domain skill — first-time project setup |
| `/manage-project` | Active | Domain skill — ongoing project management |
| `/code-note` | Active | Domain skill — add code note to managed project |
| `/check-feedback` | Active | Penny post — discover and triage feedback |
| `/write-letter` | Active | Penny post — draft and submit feedback |
| `/unpack` | Active | Process helpers thin wrapper |
| `/brainstorm-cluster` | Active | Process helpers thin wrapper |
| `/steelman` | Active | Process helpers thin wrapper |
| `/devils-advocate` | Active | Process helpers thin wrapper |

## Managed Projects

- `www.amightygirl.com` (added 2026-10-28) — Magento 1.9 store; see `reference/managed-projects.md`.
- `amg15_affiliate` (added 2026-11-06) — Python 3.7 affiliate price fetcher; see `reference/managed-projects.md`.

## Installed Packages

| Package | Status | Notes |
|---------|--------|-------|
| NLA Framework | Installed | Core skill logic via thin wrappers |
| Penny Post | Installed | Feedback conventions and skills (`/check-feedback`, `/write-letter`) |
| Process Helpers | Installed | Facilitation techniques (`/unpack`, `/brainstorm-cluster`, `/steelman`, `/devils-advocate`), pinned v0.0.1 |

## Recent Changes

- 2026-02-19: Initial creation of nla-claude-code
- 2026-02-19: First maintenance session — architecture review, all findings resolved. Added `/manage-project` skill, installed penny post, created `app/startup.md`, expanded overview pipelines, aligned skill tables.
- 2026-06-05: Framework update session. Migrated to `packages/` submodule layout (framework pinned v0.0.12, penny-post v0.0.1). Added seven framework skills as thin wrappers: `/check-updates`, `/think`, `/debrief`, `/close`, `/session-checkpoint`, `/guide`, `/export`.
- 2026-10-28: Installed process helpers (`packages/nla-process-helpers/`, pinned v0.0.1) with four thin wrappers.
- 2026-10-28: Set up first managed project, www.amightygirl.com (Magento 1.9).
- 2026-11-06: Set up amg15_affiliate (Python 3.7 cron job); upgraded its pre-NLA docs system in place.
