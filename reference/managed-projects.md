# Managed Projects

Registry of code projects managed by this NLA. Updated by `/setup-project` when new projects are added, and during ongoing management as project state changes.

---

## How This Registry Works

Each managed project gets an entry with:
- **Path** — where the project lives on the filesystem
- **Language/Framework** — detected during setup
- **Date added** — when `/setup-project` was run
- **What was deposited** — which files and skills were placed
- **Notes** — any special considerations (existing config imported, penny post enabled, etc.)

When working on a managed project, read its entry here first to understand its state.

---

## Projects

### www.amightygirl.com

- **Path:** `../www.amightygirl.com` (sibling of this NLA)
- **Language/Framework:** PHP 7.3, Magento 1.9.4.5 (theme `amg/amightygirl` on `gravdept/acumen`), WordPress via Fishpig, Gulp 3.9.1 frontend build. Remote on Bitbucket.
- **Date added:** 2026-10-28
- **What was deposited:**
  - `CLAUDE.md` — router; intent-first posture (legacy store, keep it running, OpenMage LTS upgrade only when asked), environment, git
  - `.claude/docs/conventions.md` — where code goes, theme, build, PHP, verifying changes, giveaways, WordPress, dependencies
  - `.claude/skills/friction-log/`, `.claude/skills/code-note/` — standalone
  - `.claude/reference/friction-log.md`, `.claude/reference/code-notes.md`
  - Penny post wrappers `/check-feedback`, `/write-letter` → `../nla-claude-code/packages/nla-penny-post/app/`
  - Process helpers wrappers `/unpack`, `/brainstorm-cluster`, `/steelman`, `/devils-advocate` → `../nla-claude-code/packages/nla-process-helpers/app/`
- **Notes:**
  - **Nothing is in git.** The project's `.gitignore` already excludes `CLAUDE.md` and `.claude/`, and production deploys by pulling from git — so all Claude config stays local by design. That's why the logs live at `.claude/reference/` instead of the usual `reference/`: it avoided editing the tracked `.gitignore` (which would itself deploy). History comes from the nightly disk backup, not git. Developer plans to revisit this when the site is upgraded.
  - **Imported:** existing CLAUDE.md (2025-07-03, written before the NLA framework). Preserved at `.claude/reference/CLAUDE.md.pre-nla-2025-07-03`. Its environment premise was stale — Claude Code now runs inside the dev VM (hostname `dev.amightygirl.com`), not on the Mac — so the "never run PHP" ban became "run freely inside the VM; ask before anything with effects beyond it (email, cron/newsletter queue, external APIs, bulk writes)." Also corrected: Gulp source paths (`skin/frontend/gravdept/acumen/*/src/`, not `amg/amightygirl/src/`) and cache clearing (backend is Redis, so `var/cache/` deletion doesn't work).
  - **Open question:** whether the dev DB is a production copy with real customer emails, and whether dev SMTP actually sends. If dev mail is blackholed, the email part of the "ask first" rule can be relaxed.
  - `/check-feedback` has no intake channel (penny post reads GitHub issues; this repo is on Bitbucket). Deposited anyway at developer request — a possible driver for a non-GitHub mailbox. The wrapper says so and tells Claude to stop rather than improvise.
  - Penny post and process helpers wrappers depend on this NLA staying at `../nla-claude-code/`.
  - Node isn't installed in the VM; Gulp `build/` output is tracked in git, so frontend source changes need the developer to rebuild and commit.

### amg15_affiliate

- **Path:** `../amg15_affiliate` (sibling of this NLA; `/var/scripts/amg15_affiliate` on the VM symlinks to it)
- **Language/Framework:** Python 3.7 (pinned — pydantic 2.5.3), cron job; MySQL via `mysqlclient`; Amazon Creators API through `amightygirl.creatorsapi-sdk`. Remote on Bitbucket (`amg_aaron/affiliates1.5`).
- **Date added:** 2026-11-06
- **What was deposited:**
  - `CLAUDE.md` — rewritten as a router: posture (unattended job, Python 3.7 lock), run-freely vs ask-first scripts, git, pointer to the project's docs system
  - `.claude/docs/conventions.md` — commands (venv), architecture and vendor/product pair pattern, config, flags, style, verification via `detail-run.py`, dependencies
  - `.claude/skills/friction-log/`, `.claude/skills/code-note/` — standalone; logs at `.claude/reference/`
  - Process helpers wrappers `/unpack`, `/brainstorm-cluster`, `/steelman`, `/devils-advocate` → `../nla-claude-code/packages/nla-process-helpers/app/`
  - First code note: vendor API credentials committed in `config/vendors.yml.*`
- **Notes:**
  - **Tracked in git**, unlike www. The pre-NLA `CLAUDE.md`, the four `/docs*`/`/refresh` skills and `docs/` were already committed (`cb7f401`, 2026-02-04), so the original is in history and deposits follow suit. Nothing committed by setup.
  - **Imported and upgraded the project's own docs system** (`docs/SYSTEM.md`, HANDOFF, decisions, session logs) at developer request — "where our practices are better, upgrade." Kept the formats; replaced directive language with reasons; session start reads HANDOFF only; session logs optional for small tasks; fixed the skills' invalid `user_invocable` frontmatter. Recorded as a decision in `docs/planning/decisions.md` (2026-11-06). Archived the unclosed Feb 5 session log.
  - **Corrected stale claims** in the old CLAUDE.md: migration described as in progress (done Feb 5), Bookshop/iTunes/CJ listed as active (disabled; only four Amazon regions run), `vendors.yml.dist` (doesn't exist — `vendors.yml` is a tracked symlink to `vendors.yml.all`), bare `python` (use `./venv/bin/python`).
  - **Ask-first rule:** `run.py`, `cron.sh`, `get_parents.py`, `get_sales_data.py` (live APIs with production credentials, production S3). `detail-run.py` reads only. Varnish purging (`purge.py`, and `run.py` on price changes) is not a concern per developer 2026-11-07 — `purge.py` runs freely.
  - **Open question:** how production gets code (git pull?). `.claude/settings.local.json` (globally gitignored) pre-allowed `./cron.sh:*`, `git push:*`, `python:*` and `./venv/bin/python:*`, which skipped the permission prompt for ask-first scripts. Removed at developer request 2026-11-06; the venv allow was narrowed to `./venv/bin/python detail-run.py:*`.
  - Penny post not deposited (Bitbucket, no intake channel); can be added later.
