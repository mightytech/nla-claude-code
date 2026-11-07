# Session: amg15_affiliate Setup

**Date:** 2026-11-06 – 2026-11-07
**Status:** Complete

## Intent

Set up amg15_affiliate (A Mighty Girl's Python 3.7 affiliate price fetcher) as the second managed project. It already had a working pre-NLA Claude setup from February 2026: CLAUDE.md, a `docs/` session system (SYSTEM.md, HANDOFF, decisions, session logs), and four `/docs*`/`/refresh` skills. The developer asked that where this NLA's practices are better, we upgrade the project's, not just preserve them.

## Changes Made

**In amg15_affiliate** (nothing committed; tracked in git, unlike www)
- `CLAUDE.md` rewritten as a 56-line router covering posture (unattended job, Python 3.7 lock), which scripts run freely and which need an OK, git, and a pointer to the docs system. Old version is in git history (`cb7f401`).
- `.claude/docs/conventions.md`: commands (venv), vendor/product pair pattern, live vs disabled vendors, config, flags over exceptions, style, verifying with `detail-run.py`, dependencies.
- Corrected stale claims from the old CLAUDE.md: migration "in progress" (done Feb 5), disabled vendors listed as active, nonexistent `vendors.yml.dist`, bare `python`.
- Upgraded the docs system: SYSTEM.md keeps its formats but explains instead of commanding. Session start reads HANDOFF only, session logs are optional for small tasks, an unclosed session gets an offer instead of a blocking question, and reversals get a new decision entry. Fixed the skills' invalid `user_invocable` frontmatter and generalized `/refresh`. Archived the unclosed Feb 5 session log. Added a decision entry and HANDOFF note.
- Deposited `/friction-log`, `/code-note` (logs at `.claude/reference/`) and the process helpers wrappers. First code note: vendor credentials committed in `config/vendors.yml.*`.
- `.claude/settings.local.json`: removed `./cron.sh:*`, `git push:*`, `python:*` and `./venv/bin/python:*` allows (narrowed to `detail-run.py`), so ask-first scripts get a permission prompt. Backup in the session scratchpad only.
- Varnish purging dropped as a concern at developer direction (2026-11-07); `purge.py` runs freely.

**In this NLA**
- Registered amg15_affiliate in `reference/managed-projects.md`; updated `reference/system-status.md`.
- Two friction entries: import should upgrade older practices (developer's direction), and scanning config printed credentials.

## Debrief

Ran `/debrief`. Refined conclusions, agreed with the developer:

- **Open-ended latitude still gets a preview.** I acted on "feel free to upgrade" without first listing the specific changes. Those included editing the project's existing files and writing a decision entry in the developer's voice. The developer confirmed it should have had a preview. → friction log.
- **Permission allows can silently undercut deposited rules.** Pre-existing allows for `cron.sh`, `git push` and `python` meant the ask-first rule had no prompt behind it. Setup scans settings but doesn't reconcile them. → friction log.
- **An older project had something this NLA lacks.** amg15_affiliate's HANDOFF and decisions log carried work state across sessions, and was how stale claims in its CLAUDE.md showed up. No deposit here does that. → friction log (feature idea).
- **"Preserve" was the wrong default for a well-built older system.** The developer's "upgrade where we're better" beat the task doc's "don't restructure aggressively." → friction log (logged before the debrief).
- **Redact by default when scanning config.** The credential leak came from a structural grep matching commented-out keys. → friction log (logged before the debrief).
- **What's working:** last session's open friction entries already served as a checklist (verify imported claims, check tracking before choosing paths, lead with recommendations). The developer's replies stayed short and decisive. That's evidence for the "lead with a recommendation" entry, added to it.
- **Varnish:** purging Varnish from dev doesn't matter. My reading was right and no change was needed.

## State at Close

**Working**
- amg15_affiliate is managed and ready for a Claude session. Two projects are now managed.

**Context for next time**
- amg15_affiliate changes are uncommitted in that repo. The developer plans to commit them; they'll deploy to production with the next pull if production pulls from git (still unknown).
- Open question for amg15_affiliate: how production gets code.
- `purge.py` isn't in the settings allow list, so it still prompts once despite being "run freely."
- Unverified: the process helpers wrappers from an amg15_affiliate session (same pattern as www, also unverified).

**Decisions awaiting implementation**
- `/maintain` on the 11 open friction entries: six from 2026-10-28 and five from this session (upgrade-on-import, redact config scans, preview open-ended grants, reconcile permission allows, handoff/decisions deposit). Most land in `setup-project.md`; the preview and upgrade entries should be fixed together.
- The framework letter from the 2026-10-28 session is still unsent (`gh` isn't on the VM).

**Where to pick up**
- Use Claude Code in amg15_affiliate; `/friction-log` there and bring entries back via `/manage-project`. Or run `/maintain` on the friction backlog.
