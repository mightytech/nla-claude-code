# Friction Log

Observations about how this NLA behaves — things that didn't work as expected, things that worked well, things worth watching. This is about the NLA itself, not about Claude Code behavior in managed projects (those observations live in each project's own friction log).

## How to Use This Log

Run `/friction-log` to add entries from any context. Entries are processed during `/maintain` sessions.

### Entry Types
- **output** — Something about what the NLA produced (deposited files, convention content)
- **process** — Something about how the NLA works (setup flow, management conversation)
- **documentation** — Something about the NLA's own docs (unclear, missing, contradictory)

### Severity
- **positive** — Something that worked well, worth preserving
- **minor** — Small issue, easy to address
- **moderate** — Notable issue, should be addressed
- **significant** — Serious issue, needs prompt attention

### Entry Format

#### YYYY-MM-DD: [Brief title]

- **Type:** output | process | documentation
- **Severity:** positive | minor | moderate | significant
- **Task:** setup-project | manage-project | general
- **Status:** open | investigating | resolved (YYYY-MM-DD: description)
- **Observation:** What happened
- **Expected:** What should have happened (if applicable)
- **Context:** What you were doing when you noticed
- **Proposed fix:** What might address this (if known)

Not all fields are required. Use what's relevant.

## Entries

[Newest first]

#### 2026-11-06: An open-ended "upgrade" grant was acted on without a preview

- **Type:** process
- **Severity:** moderate
- **Task:** setup-project
- **Status:** open
- **Observation:** The developer approved the amg15_affiliate deposit plan and added "where our practices are better… feel free to upgrade." I took that as permission and rewrote `docs/SYSTEM.md`, edited four existing skills, archived a session log, edited HANDOFF, and wrote a decision entry that explains the developer's reasoning in their project's permanent log. I reported all of it only afterward. The skill wrapper says "Present what you'll deposit and get confirmation before creating files", and `values.md` makes approval before any deposit non-negotiable. In the debrief the developer confirmed it should have had a preview.
- **Expected:** An open-ended grant ("feel free to…", "upgrade where it makes sense") still gets a short list of the specific changes before any are made. That matters most for edits to the project's existing files and for anything written in the developer's voice (decision entries, rationale).
- **Context:** amg15_affiliate setup, after the deposit plan was approved.
- **Proposed fix:** In `setup-project.md` step 5 (and `manage-project.md`), add: "Approval of a plan covers that plan. When the developer grants open-ended latitude, turn it into a short list of concrete changes and confirm before acting — one exchange is cheap; unreviewed edits to their files or words in their voice are not." Pairs with the upgrade-on-import entry below. When that judgment call lands, it should include the preview step.

#### 2026-11-06: Setup doesn't reconcile existing permission allows with the deposited rules

- **Type:** documentation
- **Severity:** moderate
- **Task:** setup-project
- **Status:** open
- **Observation:** amg15_affiliate's `.claude/settings.local.json` pre-allowed `./cron.sh:*`, `git push:*`, `python:*` and `./venv/bin/python:*`. So the "ask before running `run.py`/`cron.sh`" rule I deposited had no permission prompt behind it. Step 2 says to scan `.claude/` "(skills, docs, settings)", and I did. Nothing said to check the allows against the posture being deposited, and I caught the conflict only by reading closely. The developer had me remove them, narrowing the venv allow to `detail-run.py`.
- **Expected:** Setup compares existing allows with the deposited ask-first rules and flags any that bypass them, with a recommendation.
- **Context:** amg15_affiliate setup scan.
- **Proposed fix:** Add to `setup-project.md` step 2: "If settings allow commands the deposited rules say need the developer's OK, flag the conflict and recommend narrowing." Add the same check to `manage-project.md`, since allows pile up from approved prompts after setup. Also note that `settings.local.json` is often globally gitignored, so changes to it aren't recoverable from git; back it up first.

#### 2026-11-06: No deposit carries work state between sessions in a managed project

- **Type:** output
- **Severity:** minor
- **Task:** setup-project
- **Status:** open
- **Observation:** amg15_affiliate's own pre-NLA system (HANDOFF, decisions log, session logs) carried the Creators API migration across many sessions. It's also how I could verify the old CLAUDE.md: HANDOFF said the migration was done while CLAUDE.md said it was in progress. This NLA's deposits cover Claude's behavior (friction log) and codebase observations (code notes), but nothing carries the state of the work. www.amightygirl.com has nothing equivalent.
- **Expected:** Setup can offer a lightweight handoff and decision-log deposit for projects with multi-session work.
- **Context:** amg15_affiliate debrief — an older project had something this NLA doesn't offer.
- **Proposed fix:** Add an optional "handoff + decisions" template to `deposit-templates.md`, modeled on amg15_affiliate's revised `docs/SYSTEM.md` (formats with reasons, light procedures). Offer it in setup step 3 alongside the installed-package offers (see the 2026-10-28 entry on offering all packages). Consider offering it to www.amightygirl.com via `/manage-project`.

#### 2026-11-06: Import should upgrade older practices, not just preserve them

- **Type:** process
- **Severity:** minor
- **Task:** setup-project
- **Status:** open
- **Observation:** amg15_affiliate had a working pre-NLA docs system (SYSTEM.md, HANDOFF, decisions log, four skills) written in directive style ("MUST… Do not improvise"). "Import Before Overwrite" and the "existing config is extensive — don't restructure aggressively" judgment call both pushed toward keeping it as is. The developer redirected: "where our practices are better than the existing practices, feel free to upgrade." We kept the formats and replaced directives with reasons, made the session-start read lighter, and fixed invalid skill frontmatter.
- **Expected:** Setup preserves the *intent* of existing config and offers to upgrade its *practices* where this NLA's are better (intent over rules, router over monolith, light procedures), recording the change in the project's own decision log if it has one.
- **Context:** Planning the amg15_affiliate deposit.
- **Proposed fix:** Add to the "Judgment Calls" in `setup-project.md`: "Existing config is well-organized but older: keep its structure and formats, upgrade the practices — explain instead of command — and say what you changed and why."

#### 2026-11-06: Scanning config files printed credentials into the session

- **Type:** process
- **Severity:** moderate
- **Task:** setup-project
- **Status:** open
- **Observation:** To check vendor config, I grepped `config/vendors.yml.all` for key names. The pattern also matched commented-out lines holding AWS access and secret keys, which printed in full. The next read redacted values, but only because I'd seen the first one leak.
- **Expected:** Scanning config files redacts values by default, and shows keys, structure, and non-secret settings only.
- **Context:** Step 2 scan of amg15_affiliate.
- **Proposed fix:** Add to setup-project step 2: "When reading config files that may hold credentials, print key names with values redacted (e.g., `sed -E 's/(:\s*).+/\1<redacted>/'`); never print the raw file." Complements the "Never deposit secrets" non-negotiable, which covers output but not the scan.

#### 2026-10-28: Decision summaries presented options instead of a recommendation

- **Type:** process
- **Severity:** minor
- **Task:** setup-project
- **Status:** open
- **Observation:** After scanning www.amightygirl.com, I presented four open decisions with options for each. The developer's next two replies both asked "what's your read?" / "what do you recommend?" Once I led with recommendations, the conversation moved quickly and the developer's replies got short and decisive. The cardinal rule ("You propose, question, and challenge") was honored either way, but the menu put the work of forming a view on the developer.
- **Expected:** Lead each decision with a recommendation and its reasoning; the developer accepts, adjusts, or overrides.
- **Context:** Presenting scan findings and open questions before the deposit plan.
- **Proposed fix:** Add a line to `app/shared/voice.md` (or the setup flow): "When the developer has a decision to make, lead with your recommendation and why — offer alternatives only when they're realistic."
- **Evidence (2026-11-06):** In the amg15_affiliate setup, every decision led with a recommendation, and the developer's replies were short and decisive throughout ("sounds good", "yes, remove them"). The behavior held without the doc change; landing it makes it reliable.

#### 2026-10-28: Default-mode guardrail forbids edits that setup and install require

- **Type:** documentation
- **Severity:** minor
- **Task:** general
- **Status:** open
- **Observation:** CLAUDE.md's "What NOT to Do (Default Mode)" says: "Don't edit NLA files (`app/`, `reference/`) — that's what `/maintain` is for." In this session, every edit to those paths was legitimate: `setup-project.md` step 6 requires updating `reference/managed-projects.md`; `/install` updated `app/overview.md` (structure record) and `reference/installed-packages.md`; friction entries and `reference/system-status.md` were updated at close. I flagged the tension to the developer before the install, but as written the guardrail contradicts the tasks it sits beside.
- **Expected:** The guardrail protects what it's meant to — the NLA's behavior (task docs, patterns, templates, voice) — while allowing records and framework-operation edits.
- **Context:** Installing process helpers and registering a managed project during a default-mode session.
- **Proposed fix:** Reword along the lines of: "Don't change the NLA's behavior — task docs, patterns, templates, voice — outside `/maintain`. Records (`managed-projects.md`, friction and session logs, status) and edits made by framework operations (`/install`, `/update`) are expected."

#### 2026-10-28: Setup offers penny post as an optional deposit, but not other installed packages

- **Type:** documentation
- **Severity:** minor
- **Task:** setup-project
- **Status:** open
- **Observation:** `app/setup-project.md` step 3 offers penny post skills when penny post is installed, but says nothing about other packages. The developer asked for process helpers in www.amightygirl.com; that turned out to require installing process helpers in this NLA first (it existed only nested inside the framework's submodule), then hand-writing wrappers with no template in `deposit-templates.md`.
- **Expected:** Setup checks `reference/installed-packages.md` and offers each installed package that provides skills, with a generic thin-wrapper template for deposited package skills.
- **Context:** First `/setup-project` run, www.amightygirl.com.
- **Proposed fix:** Generalize the penny post bullet in step 3 to "installed packages with skills," and turn the penny-post wrapper templates into a single package-wrapper pattern (path resolved at deposit time, external dependency noted in the registry).

#### 2026-10-28: Overwriting a CLAUDE.md that git doesn't track destroys the original

- **Type:** process
- **Severity:** moderate
- **Task:** setup-project
- **Status:** open
- **Observation:** www.amightygirl.com's existing CLAUDE.md was gitignored, so replacing it with the router would have left no copy anywhere but the nightly disk backup. I saved it to `.claude/reference/CLAUDE.md.pre-nla-2025-07-03` on my own judgment — nothing in the task asked for it.
- **Expected:** Before overwriting any existing file, setup checks whether version control holds a copy, and preserves the original when it doesn't.
- **Context:** Depositing the router CLAUDE.md over a pre-NLA one.
- **Proposed fix:** Add to step 5 (or to "Import Before Overwrite" in `common-patterns.md`): if a file being replaced isn't tracked, keep the original alongside the deposit and record where in the registry. Possibly framework-relevant — any NLA that deposits files has this risk; consider a letter upstream during `/maintain`.

#### 2026-10-28: Deposit locations ignore how the project tracks and deploys files

- **Type:** documentation
- **Severity:** moderate
- **Task:** setup-project
- **Status:** open
- **Observation:** `deposit-templates.md` puts the friction log and code notes at `reference/` in the project root. In www.amightygirl.com, `.gitignore` already excludes `CLAUDE.md` and `.claude/` but not `reference/`, and production deploys by pulling from git — so the default location would have put Claude's logs on track to reach the production server. Ignoring `reference/` would have meant editing the tracked `.gitignore`, which itself deploys. We settled on `.claude/reference/`, but only because the developer and I worked through it in conversation.
- **Expected:** Setup asks (or detects) whether Claude config should be tracked in git, and how the project deploys, before choosing deposit paths.
- **Context:** Planning the deposit for a legacy site where git is the deploy mechanism.
- **Proposed fix:** Add a scan item to step 2 — read `.gitignore` for Claude-related entries and ask about deployment — and make the log location a deposit-time choice (`reference/` when tracking is wanted, `.claude/reference/` when everything stays local). Deposited skills then point at whichever path was chosen.

#### 2026-10-28: Setup imports existing config without checking it against reality

- **Type:** process
- **Severity:** moderate
- **Task:** setup-project
- **Status:** open
- **Observation:** "Import Before Overwrite" told me to preserve the existing CLAUDE.md's intent, but nothing told me to verify its claims. Three were wrong: it said Claude Code runs on a Mac and must never execute PHP (Claude Code now runs inside the dev VM, with PHP available); it gave Gulp source paths that don't exist; and its cache-clearing advice deletes `var/cache/` when the cache backend is Redis. I caught them only by checking the machine and the files on my own initiative. Carried over faithfully, they'd have kept Claude from running PHP for no reason and pointed it at files that don't exist.
- **Expected:** Import is "verify, then preserve intent": factual claims in existing config (environment, paths, commands, versions) are checked against the project and the runtime, and discrepancies are shown to the developer as decisions, not silently fixed or silently kept.
- **Context:** Scanning www.amightygirl.com's July 2025 CLAUDE.md, written before the NLA framework existed.
- **Proposed fix:** Extend step 2 of `setup-project.md` and the "Import Before Overwrite" pattern: verify factual claims where cheap (paths exist, tools are installed, config matches), and distinguish facts to check from preferences to preserve. Likely just as relevant for `manage-project.md`, since deposited config also drifts out of date.

## Patterns to Watch

- **Deposit drift** — deposited files diverging from templates in ways that cause problems
- **Convention quality** — are generated conventions specific enough to be useful?
- **Import fidelity** — does existing CLAUDE.md content survive the import process intact?
- **Setup flow** — is the first-time setup conversation smooth or confusing?
