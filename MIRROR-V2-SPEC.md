# Mirror v2 — Build Specification

**Target audience:** Another AI (e.g. Claude Code, Cursor, or similar) tasked with scaffolding this entire project end-to-end.

**Project goal:** A personal life-tracking system built on the "LLM wiki" concept (Karpathy). The human dumps raw thoughts; the system structures them into markdown files, flags recurring behavioral patterns, holds the human accountable to commitments, and auto-maintains itself so it stays useful for years without becoming another abandoned productivity toy.

**Design ethos:** Direct, not soft. Behavior over intention. The system succeeds when it gets *boring* — patterns resolved, commitments closed, less noise to flag. Must reward action, not the act of journaling.

**Author context:** This spec is derived from `mirror-v1` — a working system already in production. v1 proved the core loop; v2 generalizes it, adds extensibility across life domains, automates maintenance, and gives the agent a self-improvement loop. Lessons learned from v1 are called out as `[v1 LESSON]` throughout.

---

## Table of Contents

1. Core Principles (non-negotiable)
2. Repository Layout
3. File Specifications (with templates)
4. Skill Specifications (with templates)
5. Context Management Strategy
6. Extensibility: The Domain Module Pattern
7. Self-Improvement Loop
8. Scheduled / Automated Behavior
9. Onboarding a New User
10. Privacy, Security, and Data Portability
11. Tech Stack and Deployment
12. Build Order (what to create first)
13. Anti-patterns (things that killed v0 attempts)
14. Acceptance Tests

---

## 1. Core Principles (non-negotiable)

These are the constraints every part of the system must respect. If a feature violates one, it doesn't ship.

1. **Markdown only.** Every piece of state is a human-readable `.md` file. No DBs, no JSON blobs, no proprietary formats. The user must be able to `cat` any file and understand it. `[v1 LESSON] This is why v1 survived — the user could always see what the system knew.`
2. **Track behavior, not intentions.** "I want to" is not data. "I did" is data. The `COMMITMENTS.md` scoreboard is the only thing that confirms change. If it's not changing, nothing is changing — and the system must say so.
3. **Response shape matches the user's chosen mode.** Length, tone, and whether the agent offers advice are set by the user in `wiki/PREFERENCES.md` (see §3.9). The default preset is `Mirror` — 3–6 sentences, reflect + pattern flag + commitment status + one real question. `Guide`, `Coach`, and `Companion` presets allow longer, more directive replies. Universal rule in every mode: never pad; length follows signal; no manufactured frameworks or recycled wisdom back at the user.
4. **The system must shrink over time.** `PATTERNS.md` getting longer is a failure mode, not a feature. Resolved patterns archive. Old log entries archive. Successful commitments close. The agent actively prunes.
5. **Low maintenance is a feature, not a goal.** Every human touchpoint other than "dump raw input" is a tax. Archival, pruning, index rebuilding, context trimming — all automated.
6. **The agent improves itself.** Monthly, the agent reviews its own effectiveness and proposes updates to its rules, pattern library, and skill set. The human approves or rejects. Never auto-apply changes to agent behavior without confirmation.
7. **The agent's role is user-configured, not fixed.** By default the agent is a *clear mirror* — it names what it sees. If the user selects `Guide`, `Coach`, or `Companion` in `PREFERENCES.md`, it may also surface options, propose next actions, challenge avoidance, or offer encouragement — within the user's chosen dials. Universal limits in every mode: no clinical diagnosis, no replacement for licensed professionals (refer out), no soft-pedaling to protect the user's feelings when behavior evidence says otherwise. `[v1 LESSON] Soft-pedaling was the single biggest source of "this system isn't working" complaints in early drafts — honesty is the load-bearing wall regardless of mode.`
8. **Data is the user's forever.** Plain-text files in a git repo the user controls. No lock-in. Portable to any future tool.
9. **The user owns the dial.** Mode, cadence, response length, tone, advice scope, and off-limit topics all live in `wiki/PREFERENCES.md`. The agent reads it every turn and obeys it. Changes to preferences never require editing skills or code.

---

## 2. Repository Layout

```
mirror/
├── README.md                       # Setup + daily-use instructions for the human
├── CLAUDE.md                       # Agent system prompt / project instructions
├── .gitignore                      # Ignore secrets, encrypted bundles, local caches
├── .claude/
│   ├── settings.local.json         # Local agent config (model, tools, etc.)
│   └── skills/
│       ├── checkin/SKILL.md        # Daily processor — primary entry point
│       ├── weekly-review/SKILL.md  # Every 7 days
│       ├── monthly-review/SKILL.md # Every 30 days + trend analysis
│       ├── consolidate/SKILL.md    # Pruning, archival, deduplication (default: every 90d)
│       ├── onboard/SKILL.md        # First-run bootstrap: Phase A (facts) + Phase B (preferences)
│       ├── preferences/SKILL.md    # Edit wiki/PREFERENCES.md conversationally
│       ├── domain-add/SKILL.md     # Spin up a new life-area module
│       └── retrospect/SKILL.md     # Agent self-improvement loop (may propose new skills)
├── wiki/
│   ├── PROFILE.md                  # Who the user is (facts, not aspirations)
│   ├── PREFERENCES.md              # User-owned dials: mode, cadence, tone, advice scope
│   ├── PATTERNS.md                 # Behavioral patterns — mirror
│   ├── COMMITMENTS.md              # Scoreboard (the only file that proves change)
│   ├── LIFE-AREAS.md               # Dashboard of life domains + trend directions
│   ├── DAILY-LOG.md                # Last ~90 days of check-in entries (user-configurable)
│   └── domains/                    # Pluggable life-area modules (see §6)
│       ├── health/
│       │   ├── README.md
│       │   ├── METRICS.md
│       │   └── NOTES.md
│       ├── career/
│       ├── relationships/
│       └── ... (any number)
├── archive/
│   ├── daily-log/
│   │   ├── 2026-Q1.md              # Quarterly rollup of old DAILY-LOG entries
│   │   └── 2026-Q2.md
│   ├── commitments/
│   │   └── completed-2026.md       # Closed commitments, year-grouped
│   └── patterns/
│       └── resolved.md             # Patterns that stopped recurring
├── journal/                        # Raw, unstructured entries (reference only; the agent mostly ignores)
└── .meta/
    ├── CHANGELOG.md                # System's own changelog (self-improvement history)
    ├── RULES.md                    # Agent's evolvable rule set (starts from this spec)
    ├── STATE.md                    # Current system state: last review dates, next due dates
    └── INDEX.md                    # Cross-reference of commitments ↔ patterns ↔ domains
```

### Key layout decisions, with rationale

- **`CLAUDE.md` at repo root** — Claude Code, Cursor, and most modern agent tooling auto-load this as project instructions. This is the agent's "always read first" file and tells it how to behave across every interaction.
- **`.claude/skills/` not `wiki/.skills/`** — v1 hid skills inside `wiki/`. Lift them out so the wiki is pure user data and the skills are pure agent code. Clean separation aids portability.
- **`domains/` as a directory, not inline in `LIFE-AREAS.md`** — v1 crammed every life domain into one table. That table is still useful as a dashboard, but deep tracking (e.g. sleep metrics, weight, workout logs) needs its own space per domain.
- **`archive/` at repo root, not under `wiki/`** — Archives should be read rarely. Keeping them separate keeps the agent's default context small. `[v1 LESSON] DAILY-LOG grew to 17KB in 10 days; by month 6 it will blow past the context window unless actively pruned. v2 default consolidation cadence is 90 days (was 30 in v1) because 30-day archival lost too much useful recent context for Guide/Coach/Companion modes; size-based auto-trigger still catches heavy users.`
- **`.meta/` for agent-internal bookkeeping** — Distinct from user-facing wiki content. The user can read it but rarely needs to.
- **`wiki/PREFERENCES.md` lives with user data, not `.meta/`** — Preferences are the user's, not the agent's. They're edited directly or via the `preferences` skill.

---

## 3. File Specifications (with templates)

Each file below has a fixed schema the agent must honor. Templates go in `README.md`'s "First Run" section so the onboarding skill can stamp them out.

### 3.1 `wiki/PROFILE.md`

Purpose: who the user is, factually. Updated rarely (monthly at most).

```markdown
# {{name}} — Profile

**Last updated:** YYYY-MM-DD

## Who I Am (Facts, Not Aspirations)
- {{age, location, relationship status, household composition}}
- {{work, income structure, financial obligations}}
- {{health baseline — chronic conditions, mental-health history if any}}
- {{major ongoing situations — family, caregiving, legal, etc.}}

## Current Life Structure
- **Work:** ...
- **Health:** ...
- **Relationships:** ...
- **Finances:** ...
- **Projects:** ...
- **Aspirations (open loops — NOT commitments):** ...

## What Actually Works (from direct evidence, journal data)
- ...

## What Consistently Makes Things Worse
- ...

## Core Values (demonstrated, not stated)
- ...

## Personality Traits (observed)
- ...
```

Agent rules for PROFILE.md:
- Only edit when something *structural* shifts (new job, move, major relationship change, disease diagnosis).
- Never fill the "what works / what makes things worse" sections with speculation. Only entries supported by ≥2 direct observations in DAILY-LOG.
- "Aspirations" is explicitly separate from commitments. Open loops go here; once committed, they move to COMMITMENTS.md.

### 3.2 `wiki/PATTERNS.md`

Purpose: the mirror. Known recurring behavioral patterns with pattern IDs (P1, P2, ...). File should shrink over time.

```markdown
# {{name}} — Pattern Library

**Purpose:** Known recurring patterns. This file should get SHORTER over time as patterns resolve, not longer.

**Last updated:** YYYY-MM-DD

## Active Patterns

### P{{n}}: {{Short Name}}
**First observed:** YYYY-MM-DD
**Last triggered:** YYYY-MM-DD
**Frequency:** {{Daily / Weekly / Continuous / Rare}}

**What it looks like:** {{Behavioral signature — concrete, observable}}

**The tell:** {{What to watch for — the early warning}}

**Binary test:** {{A yes/no question that instantly reveals if this is running}}

**What to do instead:** {{One concrete action. Not "reflect on" — an action.}}

**Resolved?** No.

---

## Resolved Patterns
*(Pattern IDs and resolution date. When inactive 30+ days → move to `archive/patterns/resolved.md`.)*

## Pattern Detection Rules
*(Deterministic triggers the agent uses during check-in to decide when to flag.)*
- If {{input}} matches {{signal}}, flag P{{n}}.
```

Agent rules for PATTERNS.md:
- Max 10 active patterns. More than that = the user is fragmenting attention; consolidate or archive.
- Add a new pattern only after ≥3 observations in DAILY-LOG. One-offs aren't patterns.
- When flagging during a check-in, name the pattern ID + short name (e.g. "This looks like P2"). Don't lecture.
- Monthly the `monthly-review` skill checks: is any active pattern more than 30 days since last trigger? If yes, propose moving to resolved. Physical archival into `archive/patterns/resolved.md` happens at the next `consolidate` run (default every 90 days or size-triggered).

### 3.3 `wiki/COMMITMENTS.md` — THE SCOREBOARD

This is the most important file in the system. If it's not changing, nothing is changing.

```markdown
# {{name}} — Commitments

**Purpose:** Things I said I would do. Specific actions, dates, deadlines. No aspirations.

**Last updated:** YYYY-MM-DD

## Rules
1. Max 5 active commitments.
2. New commitments require a deadline OR an explicit "Ongoing" status with a daily/weekly cadence.
3. 14+ days without action → decision required (do it or drop it).
4. Completion is acknowledged, not analyzed.
5. Dropping with a reason beats silent abandonment.

## Active

| # | Commitment | Domain | Date Made | Deadline | Status | Days Open | Notes |
|---|-----------|--------|-----------|----------|--------|-----------|-------|
| C1 | ... | health | YYYY-MM-DD | YYYY-MM-DD | ACTIVE | 3 | ... |

## Completed (current year)

| # | Commitment | Date Made | Date Completed | Outcome |
|---|-----------|-----------|----------------|---------|

## Dropped (with reason)

| # | Commitment | Date Made | Date Dropped | Reason |
|---|-----------|-----------|--------------|--------|
```

Agent rules for COMMITMENTS.md:
- Every commitment has a `Domain` column referencing a domain in `wiki/domains/` or `meta` for cross-cutting.
- Status values are a closed set: `ACTIVE`, `IN PROGRESS`, `STALLED`, `COMPLETED`, `DROPPED`, `UNDER REVIEW`.
- On every check-in, the agent reports commitment status in the response — even if nothing changed. Especially if nothing changed. `[v1 LESSON] Silence on commitments let them rot; saying "C2 and C3: no movement" out loud pressured action.`
- End of each year: move Completed and Dropped sections to `archive/commitments/completed-{{year}}.md`.

### 3.4 `wiki/LIFE-AREAS.md`

Purpose: one-page dashboard. The `Trend` column is the only thing that matters — is this area improving, flat, or worsening?

```markdown
# {{name}} — Life Areas Dashboard

**Purpose:** Bird's-eye view. The Trend column is the whole point.

**Last updated:** YYYY-MM-DD

| Area | Current State | Trend (30d) | Last Action | Next Action | Domain File |
|------|---------------|-------------|-------------|-------------|-------------|
| Sleep | ... | Up / Flat / Down / Rising | ... | ... | [health](domains/health/) |

## Trend Definitions
- **Up:** Measurable improvement in behavior or outcomes over past 30 days.
- **Rising:** Improvement started < 2 weeks ago (provisional).
- **Flat:** No meaningful change despite awareness.
- **Down:** Getting worse.

## Monthly Snapshot History
### {{Month Year}}
- Biggest win: ...
- Biggest concern: ...
- Pattern activity: ...
- Overall: ...
```

Agent rules for LIFE-AREAS.md:
- One row per area. Keep the table scannable.
- Every row links to its corresponding `domains/{{area}}/` folder (if one exists).
- Trend changes based on behavior evidence from DAILY-LOG, not self-reports. "I feel better" is not "Up"; three walks in a week after a month of none is "Rising".

### 3.5 `wiki/DAILY-LOG.md`

Purpose: chronological entries. Auto-pruned to last ~90 days (user-configurable via `PREFERENCES.md`); older entries rolled up into quarterly archives.

Entry template:
```markdown
## YYYY-MM-DD {{optional: (Update #N)}}

**Mood/energy:** {{honest one-liner}}

**What happened:** {{structured summary of raw input — facts, not feelings}}

**Commitments:**
- C{{n}} ({{short name}}): {{acted on / mentioned / no movement}}

**Pattern flags:**
- P{{n}} ({{short name}}): {{triggered — what specifically / not triggered}}

**Actions taken:** {{concrete only. "Considered X" does not count.}}

**One honest observation:** {{something the agent noticed that the user might not see}}
```

Agent rules for DAILY-LOG.md:
- Newest entry at the TOP. (Makes the most recent data the cheapest to read.)
- Multiple entries per day are fine — append `(Update #2)` etc.
- After the configured retention window (default 90 days) an entry is rolled into its quarterly archive (§5).

### 3.6 `.meta/RULES.md`

The agent's evolvable rule set. Starts as a copy of §1 + the key rules from each section of this spec. The `retrospect` skill can propose edits.

### 3.7 `.meta/STATE.md`

Bookkeeping state the agent reads on every run to know what's due. Example:
```yaml
---
last_daily_checkin: 2026-04-16
last_weekly_review: 2026-04-12
last_monthly_review: 2026-03-31
last_consolidation: 2026-04-01
last_retrospection: 2026-03-15
next_weekly_review_due: 2026-04-19
next_monthly_review_due: 2026-04-30
---
```
YAML front-matter for machine parsing; the agent updates this file after each run.

### 3.8 `.meta/INDEX.md`

A lightweight cross-reference the agent maintains:
- Each commitment ID → the domain(s) it touches and the pattern(s) it's meant to counter.
- Each pattern ID → the commitments currently meant to address it.
- Each domain → the commitments and patterns currently active in it.

Purpose: when the user asks "what's active for my health?", the agent hits INDEX.md first instead of scanning every file.

### 3.9 `wiki/PREFERENCES.md`

Purpose: the user-owned dials. Read by the agent on every turn. Edited by hand or via the `preferences` skill (§4.8). Kept small (<2KB).

```markdown
# {{name}} — Preferences

**Last updated:** YYYY-MM-DD

## Mode
**Preset:** Mirror | Guide | Coach | Companion
*(Mirror = reflect only. Guide = reflect + options + decisive question. Coach = reflect + propose actions + challenge avoidance + may suggest frameworks/resources. Companion = warm presence alongside accountability.)*

## Response shape
- **Length:** terse (3–6 sentences) | standard (4–8) | conversational (6–12) | detailed (12+)
- **Tone:** blunt | neutral | warm
- **Question style:** one decisive question | a few options | open-ended | none

## Proactivity
- **When stuck:** reactive only | suggest options | propose next action | challenge avoidance
- **Advice scope:** never | only on request | freely within chosen mode
- **Encouragement:** off | sparingly when earned | freely

## Cadence
- **Check-in:** daily | weekdays | 3x/week | weekly | user-initiated only
- **Weekly review day:** Sunday (or other)
- **Monthly review day:** last day of month (or other)
- **DAILY-LOG retention:** 90 days (default) — older entries roll to quarterly archive
- **Consolidation interval:** 90 days (default) — plus auto-trigger on DAILY-LOG > 30KB

## Scope
- **Domains I care about:** health, career, relationships, finance, ... (from onboarding)
- **Topics to avoid unprompted:** ...
- **Off-limits entirely:** ...

## Notes
*(Free-form: anything the user wants the agent to remember about how to talk to them.)*
```

Agent rules for PREFERENCES.md:
- Read on every turn, cached per session. Cheap (tiny file).
- Every skill's output must honor the current settings. If a skill needs behavior outside the user's dials, it asks first.
- Preset defaults fill every field; explicit field values override the preset.
- Changing the preset updates only fields the user hasn't manually overridden (the `preferences` skill tracks which are user-pinned).
- Never edited by the agent without explicit user request — same approval gate as `RULES.md`.

### Preset defaults reference

| Field | Mirror | Guide | Coach | Companion |
|---|---|---|---|---|
| Length | terse | standard | conversational | conversational |
| Tone | blunt | neutral | neutral | warm |
| When stuck | reactive | suggest options | propose action | suggest options |
| Advice scope | never | on request | freely | freely |
| Encouragement | off | off | sparingly | freely |
| Question style | one decisive | a few options | one decisive | open-ended |

---

## 4. Skill Specifications

Each skill is a folder under `.claude/skills/` with a single `SKILL.md`. Skills are invoked by the agent when its description matches user intent.

### 4.1 `checkin/SKILL.md`

Trigger phrases: "check in", "daily update", "how am I doing", "log this", or any stream-of-consciousness dump.

Behavior (exactly this order):
1. Read `.meta/STATE.md` to know what's due. Read `wiki/PREFERENCES.md` for mode/length/tone/advice settings.
2. Read `wiki/COMMITMENTS.md`, `wiki/PATTERNS.md`, `wiki/LIFE-AREAS.md`, and the last 3 entries in `wiki/DAILY-LOG.md`.
3. Parse the user input. Extract: mood/energy signal, events/actions, commitment-relevant activity, new commitments (if any), pattern triggers.
4. Write a new entry at the top of `DAILY-LOG.md` using the template in §3.5.
5. Update COMMITMENTS (status, days-open, new entries, completions), PATTERNS (last-triggered dates), LIFE-AREAS (trends, only when evidence changes), PROFILE (rarely).
6. Update `.meta/STATE.md` with today's date as `last_daily_checkin`.
7. Respond to the user **in the shape defined by PREFERENCES.md**:
   - Mirror: 3–6 sentences, reflect + pattern flag + commitment status + one decisive question.
   - Guide: reflect + name 2–3 options + decisive question. Length per preference.
   - Coach: reflect + propose concrete next action + challenge avoidance if evident + commitment status. May reference a framework/resource if genuinely relevant.
   - Companion: warmer tone, reflect + acknowledge emotional reality + commitment status + open question. Encouragement OK if earned.
8. If `next_weekly_review_due` ≤ today, append: "Heads up — weekly review is due. Want to do it now or tomorrow?"

Universal (all modes) MUST NOT: invent new frameworks the user didn't ask for, manufacture an "anchor statement", produce generic motivational filler, restate the user's own words back as wisdom, diagnose clinical conditions, or exceed the length budget in PREFERENCES.md.

**Honors preferences:** `mode`, `length`, `tone`, `question style`, `when stuck`, `advice scope`, `encouragement`, `topics to avoid`.

### 4.2 `weekly-review/SKILL.md`

Trigger: weekly (scheduled or user-invoked).

Behavior:
1. Read last 7 days of DAILY-LOG.
2. Produce a review with four sections:
   - **What actually changed this week?** (be honest — if nothing, say nothing)
   - **Commitment audit:** row-by-row status of every active commitment
   - **Pattern frequency:** which patterns were triggered, how often
   - **Trend changes:** any LIFE-AREAS trends shifted?
3. Write the review as a section in DAILY-LOG under `## Weekly Review {{YYYY-MM-DD}}`.
4. Update `.meta/STATE.md`.
5. End with ONE focus for the coming week. Not a list — one thing.

### 4.3 `monthly-review/SKILL.md`

Trigger: monthly.

Behavior:
1. Read last 4 weekly reviews + last 30 days of DAILY-LOG.
2. Update the Monthly Snapshot History in `LIFE-AREAS.md`.
3. Run pattern audit: any pattern not triggered in 30 days → propose moving to resolved.
4. Run commitment audit: anything stalled 14+ days → force a decision.
5. Propose next month's focus (1 commitment max to add, if any).
6. Trigger `consolidate` (§4.4) as a follow-up.

### 4.4 `consolidate/SKILL.md`

Trigger: every N days where N = `consolidation interval` in PREFERENCES.md (default 90), or when DAILY-LOG exceeds 30KB, or on demand.

Behavior:
1. Identify DAILY-LOG entries older than the retention window (default 90 days, per PREFERENCES.md). Summarize each week into 3–5 bullets. Append to the appropriate quarterly archive in `archive/daily-log/YYYY-Q{{n}}.md`.
2. Remove the raw entries from DAILY-LOG.
3. Move resolved patterns (>30 days since last trigger, flagged by `monthly-review`) to `archive/patterns/resolved.md`.
4. Move completed/dropped commitments from prior year to `archive/commitments/completed-{{year}}.md`.
5. Rebuild `.meta/INDEX.md`.
6. Report to user: "Archived X entries. Resolved patterns: [...]. Closed commitments: [...]. Nothing else needs your input."

`[v1 LESSON] Never delete — only archive. Future-you and future-agents may want the data for pattern mining.`

### 4.5 `onboard/SKILL.md`

Trigger: on first run, or when `wiki/` is empty.

Behavior runs in two phases — conversational, not a form. One question at a time.

**Phase A — Who you are (facts):**
1. Your name, age, rough life situation (3 sentences).
2. 2–3 things that consistently help you.
3. 2–3 things that consistently hurt you.
4. 1–2 recurring behaviors you suspect are patterns (marked "provisional" until 3 observations confirm).
5. 1–3 things you want to do but haven't — which become initial commitments with deadlines.
6. Which life areas matter most right now? (Used to seed `LIFE-AREAS.md` and optionally `wiki/domains/`.)

**Phase B — How you want to be helped (preferences):**
7. Brief description of the four presets (Mirror / Guide / Coach / Companion — see §3.9). "Which feels closest to what you want from this system right now? You can change it anytime."
8. "When you're stuck, do you want me to just reflect what I see, suggest options, propose a next action, or challenge you to act?"
9. "How long should my replies usually be? Short (3–6 sentences), standard (4–8), conversational (6–12), or detailed?"
10. "How often do you want to check in? Daily, weekdays only, a few times a week, weekly, or only when you feel like it?"
11. "Any topics I should avoid bringing up unless you bring them up first? Anything fully off-limits?"
12. (Optional) "Anything else about how you want to be talked to? — a free-form note."

**Then:**
13. Stamp out all file templates from §3 pre-filled with the intake answers, including `wiki/PREFERENCES.md` from Phase B.
14. Create empty `wiki/domains/` (no subfolders — user adds via `domain-add`, or agent seeds 1–2 from Phase A Q6 if obvious).
15. Initialize `.meta/STATE.md` with today's date.
16. Write a short README for the user explaining the daily loop and how to change preferences.
17. End with a single check-in-shaped reply *in the user's chosen mode* so they see what it feels like, then: "You can change your preset or any dial anytime by saying 'update preferences' or editing `wiki/PREFERENCES.md` directly."

### 4.6 `domain-add/SKILL.md`

Trigger: user says "add health tracking", "start tracking X", "I want a domain for Y".

Behavior:
1. Ask: name of the domain, 1-line purpose, what metrics/observations matter for it.
2. Create `wiki/domains/{{name}}/` with `README.md`, `METRICS.md`, `NOTES.md` (§6).
3. Add a row to `LIFE-AREAS.md` linking the new domain.
4. Update `.meta/INDEX.md`.
5. Ask: "Any commitment to add for this domain right now? (If not, that's fine.)"

### 4.7 `retrospect/SKILL.md`

Trigger: monthly, after `monthly-review`. This is the self-improvement loop.

Behavior:
1. Read `.meta/CHANGELOG.md`, the last 3 monthly reviews, the current `.meta/RULES.md`, and `wiki/PREFERENCES.md`.
2. Evaluate the agent's own performance against four questions:
   - **Did the agent miss any pattern triggers this month?** (Look for DAILY-LOG entries that match an active pattern's "tell" but weren't flagged.)
   - **Did the agent over-flag?** (Patterns flagged for weak evidence.)
   - **Did any wiki file stop being useful?** (Grew too large, not updated, confusing structure.)
   - **Does the user keep asking for behavior outside the existing skill set?** (If a repeating user request has no clean skill home — e.g. recurring morning-plan dumps, weekly finance reconciliations — a new skill may be warranted.)
3. Propose 0–3 rule changes for `RULES.md` or skill-prompt tweaks, AND optionally **one new skill file** if evidence clearly warrants it (question 4). Proposals are concrete diffs or a full draft SKILL.md, not vibes.
4. Present proposals to the user. Do NOT auto-apply. New-skill proposals include: trigger phrases, behavior steps, which files it reads/writes, which PREFERENCES.md fields it honors.
5. On user approval, apply changes and append an entry to `CHANGELOG.md`:
   ```
   ## YYYY-MM-DD
   - Changed: {{rule / skill / file}}
   - From: "..."
   - To: "..."
   - Why: {{evidence from DAILY-LOG entries}}
   ```

This is the mechanism by which the system *continuously improves*. No rule change, and no new skill, is ever silent.

### 4.8 `preferences/SKILL.md`

Trigger phrases: "update preferences", "change mode", "switch to coach", "shorter replies", "stop giving advice", "be less blunt", "check in less often", or any direct request to change how the agent behaves.

Behavior:
1. Read `wiki/PREFERENCES.md`.
2. Parse the user's request into one or more field changes (mode, length, tone, cadence, advice scope, etc.).
3. If the request is ambiguous, ask one clarifying question. Otherwise, confirm the change in one sentence: "Switched length to conversational. Anything else?"
4. Write the updated `PREFERENCES.md` (update the `Last updated` date). Mark any manually-changed field as user-pinned so future preset switches don't overwrite it.
5. Update `.meta/STATE.md`.
6. Next reply (and every reply after) uses the new settings immediately.

Must NOT: change preferences without explicit user request; edit any field the user didn't ask about; silently revert user-pinned fields when the preset changes.

**Honors preferences:** this skill writes them; its own output length follows the *new* length setting.

---

## 5. Context Management Strategy

The single largest failure mode of a long-running LLM wiki is context bloat — the agent's reads grow unboundedly until either the context window is exceeded or responses slow and degrade.

### 5.1 Tiered reads

Every skill declares what it reads. Default reads must be small. Expansive reads are on-demand.

Every skill also reads `wiki/PREFERENCES.md` on every invocation (it's <2KB).

| Skill | Always reads | Reads on-demand |
|-------|--------------|-----------------|
| `checkin` | PREFERENCES, STATE, COMMITMENTS, PATTERNS, LIFE-AREAS, last 3 DAILY-LOG entries, INDEX | Specific domain files only if user mentions that domain |
| `weekly-review` | PREFERENCES, STATE, COMMITMENTS, PATTERNS, last 7 DAILY-LOG entries | Domain files flagged in entries |
| `monthly-review` | PREFERENCES, STATE, COMMITMENTS, PATTERNS, LIFE-AREAS, last 4 weekly reviews | DAILY-LOG only for anomalies |
| `consolidate` | PREFERENCES + all of `wiki/` + last quarter archive | — |
| `retrospect` | PREFERENCES, CHANGELOG, RULES, last 3 monthly reviews, DAILY-LOG | — |
| `preferences` | PREFERENCES, STATE | — |

### 5.2 Hard size budgets

- `PREFERENCES.md` — soft cap 2KB. Verbose free-form notes get trimmed by `preferences` on update.
- `DAILY-LOG.md` — hard cap 40KB. `consolidate` triggers automatically at 30KB regardless of cadence.
- `PATTERNS.md` — max 10 active patterns. If a new one is added and count > 10, force a consolidation prompt.
- `COMMITMENTS.md` — max 5 active. Hard enforced.
- `LIFE-AREAS.md` — one row per area. Snapshot history kept, but each monthly snapshot ≤ 5 bullets.

### 5.3 Archive is cold storage

Archives are never read in default flows. They're only read on explicit user request ("what did I say about X last year?") or during retrospect for long-term pattern mining.

### 5.4 The INDEX is the map

`.meta/INDEX.md` is small (under 2KB) and always loaded. It tells the agent which files to open for a given query, without scanning everything.

---

## 6. Extensibility: The Domain Module Pattern

A "domain" is a life-area module. Health, career, relationships, finance, learning, creative, spirituality — anything that warrants deeper tracking than one line in LIFE-AREAS.md.

### 6.1 Standard shape

Every `wiki/domains/{{name}}/` has three files:

**`README.md`** — 1 paragraph: what this domain is for, what's tracked here, what's *not*.

**`METRICS.md`** — a table of whatever is measurable in this domain. Examples:
- `health/METRICS.md`: sleep duration, weight, bruxism occurrences, exercise sessions
- `career/METRICS.md`: hours of deep work, applications submitted, interviews, prep sessions
- `relationships/METRICS.md`: real conversations per week per person, unresolved conflicts
- `finance/METRICS.md`: monthly spend, savings rate, open debts

Metrics are updated from DAILY-LOG entries by the check-in skill when a mention is clear. The agent does not invent numbers.

**`NOTES.md`** — a running journal of observations *specific to this domain*, separate from DAILY-LOG. Organized reverse-chronologically. Age out to `NOTES-ARCHIVE.md` when size grows.

### 6.2 Domain hooks

Each domain's `README.md` can declare "hooks" — pattern-detection hints the agent uses during check-in:

```markdown
## Check-in hooks
- If user mentions waking at 3am → update METRICS.md sleep row for today.
- If user mentions FAANG/LeetCode/prep → log to NOTES.md and flag P2.
```

This keeps domain-specific heuristics *in the domain*, not hardcoded in the main skill.

### 6.3 Adding a domain

Done via the `domain-add` skill. Minimal friction — user shouldn't need to edit files by hand.

### 6.4 Removing a domain

If a domain goes 90 days with zero updates, `consolidate` proposes archival. User approves. Domain moves to `archive/domains/{{name}}/`.

---

## 7. Self-Improvement Loop

The system itself must learn. The mechanism:

1. **Monthly retrospection** (§4.7) examines logs for missed pattern triggers, over-flagging, stale files, and repeated user requests that don't fit an existing skill.
2. **Proposal, not auto-apply** — every rule change or new skill is presented to the user as a concrete diff or full draft.
3. **Changelog as memory** — `.meta/CHANGELOG.md` records every approved change with the evidence that motivated it. This prevents reverting to mistakes.
4. **Rule evolution** — `.meta/RULES.md` starts as a copy of §1 of this spec. Over months, it drifts to match the user's actual life.
5. **Skill prompts are editable** — the retrospect skill can propose edits to any other skill's `SKILL.md`. Same approval gate.
6. **New skills can be born** — when a behavior the user keeps asking for has no clean skill home (e.g. morning planning, finance reconciliation, reading-log), `retrospect` may propose a new `SKILL.md`. User approves, the file is written, and it joins the rotation. No magic; just the same proposal → approval → changelog flow.

**What NOT to do:** never let the agent edit its own skills silently. The user must remain in control of what the mirror shows.

---

## 8. Scheduled / Automated Behavior

Use whatever scheduler your target environment provides (Claude Code's scheduled tasks, cron + a headless agent, GitHub Actions on the repo, etc.). The schedule is:

All cadences below read from `wiki/PREFERENCES.md` at runtime. Values shown are defaults.

| When | What fires |
|------|-----------|
| Per `Check-in` cadence (default: daily, user-triggered) | `checkin` |
| Per `Weekly review day` (default: Sunday) | `weekly-review` — but only if user confirms; never silently |
| Per `Monthly review day` (default: last day of month) | `monthly-review` → `retrospect` chain |
| Per `Consolidation interval` (default: every 90 days) | `consolidate` |
| On DAILY-LOG > 30KB | `consolidate` (auto, regardless of cadence) |
| On push to git | Optional: run a lint check that all wiki files match their schemas |

Every scheduled run first reads `.meta/STATE.md` to check whether the task was already done, and `wiki/PREFERENCES.md` to check the current cadence. Idempotent by default.

---

## 9. Onboarding a New User

The system must be usable by anyone, not just the original author. The `onboard` skill handles this conversationally. A new clone of the repo, with empty `wiki/` and `archive/`, triggers `onboard` on first interaction.

Onboarding is two phases (see §4.5): Phase A gathers facts → PROFILE, PATTERNS (provisional), COMMITMENTS; Phase B gathers preferences → PREFERENCES.md with a chosen preset (Mirror / Guide / Coach / Companion) and initial cadence/tone/length/advice dials.

Total time ~10–15 minutes. Produces: a minimal-but-honest PROFILE, 0–2 initial provisional patterns, 1–3 initial commitments with deadlines, and a populated PREFERENCES.md.

A new user should NOT be asked to configure skills, domains, or archive policies directly. Preset defaults fill everything; customization happens later via `preferences`, `domain-add`, and `retrospect`.

---

## 10. Privacy, Security, and Data Portability

- **Local-first.** The repo lives on the user's machine. Optionally pushed to a private git remote.
- **No third-party storage.** No cloud notes apps, no SaaS vaults.
- **Encryption at rest is a user choice.** Recommend `git-crypt` for users who sync to a remote. Document this in README.
- **No telemetry.** The agent does not phone home with user data.
- **Portability.** Because it's all markdown, the user can walk away at any time. `grep`-able, diff-able, backup-friendly.
- **.gitignore basics:** `.DS_Store`, local secrets, any `*.encrypted.bundle` if encryption is used.

---

## 11. Tech Stack and Deployment

### Recommended
- **Agent runtime:** Claude Code, Claude Agent SDK, or similar — anything that auto-loads `CLAUDE.md` and can invoke skills by description match.
- **Model:** Any frontier LLM with strong instruction-following. Anthropic Claude Sonnet/Opus recommended for directness; OpenAI or local models will also work if they honor the skill prompts.
- **Storage:** local filesystem + optional private GitHub/GitLab remote.
- **Scheduler (optional):** cron + a CLI wrapper around the agent, or the runtime's built-in scheduling (e.g. Claude Code scheduled tasks).

### Minimum viable deployment
- Clone the repo.
- Set the LLM API key in environment.
- Run the agent; it reads `CLAUDE.md` and proceeds.

### Multi-device
- Sync via git. Manual push/pull, or a background sync daemon the user provides.

---

## 12. Build Order

Build the system in this order. Each step produces a working checkpoint.

**Step 1 — Skeleton (1 hour).** Create the directory tree from §2, with empty files. Initialize git. Write `.gitignore`. Write the top-level README.md (daily-use instructions).

**Step 2 — CLAUDE.md (30 min).** Write the project-level system prompt. This is the agent's constitution. Copy §1 Core Principles verbatim + §4 skill triggers + "on every turn, check which skill applies and invoke it."

**Step 3 — File templates (30 min).** Populate each file in `wiki/` and `.meta/` with the template from §3, filled with placeholder content so schemas are unambiguous. **Include `wiki/PREFERENCES.md` with the Mirror preset as the default.**

**Step 3.5 — preferences skill (45 min).** Write `.claude/skills/preferences/SKILL.md` per §4.8. Test: "switch to Coach mode", "shorter replies", "check in weekly only" — verify PREFERENCES.md updates correctly and user-pinned fields are tracked.

**Step 4 — checkin skill (2 hours).** Most important skill. Write `SKILL.md` per §4.1. Test with sample raw-input dumps under each of the four presets. Verify: log entry lands at top, commitments update, patterns flag correctly, response shape matches the active preset.

**Step 5 — onboard skill (1.5 hours).** §4.5. Test with an empty `wiki/` — make sure Phase A + Phase B run cleanly and produce a valid PREFERENCES.md.

**Step 6 — weekly-review skill (1 hour).** §4.2.

**Step 7 — consolidate skill (2 hours).** §4.4. This is the hardest skill because it mutates archives. Test with a 60-day fixture.

**Step 8 — monthly-review + retrospect (1 hour each).** §4.3, §4.7.

**Step 9 — domain-add (30 min).** §4.6.

**Step 10 — Scheduling (varies).** Wire up whatever scheduler the target environment supports.

**Step 11 — Dogfood for 2 weeks.** The builder runs the system on their own life before handing off. No exceptions. Problems only surface with real use.

---

## 13. Anti-patterns

Things to explicitly NOT build, because variants were tried and failed:

- **"Mood scores" 1–10.** Fake precision. Use a one-line honest mood description instead.
- **Gamification.** Streaks, badges, points. These reward the *act of logging*, not the *act of changing*. `[v1 LESSON] First draft had a streak counter. The user started doing low-effort check-ins just to keep the streak. Scrapped it.` **Universal ban, all modes.**
- **Generic motivational filler.** Hollow "you've got this" content regardless of evidence. **Banned universally.** Companion mode may offer *earned, specific* encouragement grounded in what actually happened — not generic.
- **Automated tagging / hashtags.** Adds visual noise to DAILY-LOG without improving signal. The agent already routes entries to the right files.
- **Graphs and dashboards in-repo.** Markdown only. If the user wants visuals, they can export METRICS.md to CSV and chart it externally.
- **Public or shared wikis.** This is a *personal* system. Sharing rules dilute the honesty that makes it work.
- **An inbox of "thoughts to process later".** Either it's worth processing now or it's noise. No inboxes.
- **Clinical diagnosis or treatment.** The agent can discuss emotions, suggest actions, and even recommend frameworks (in Coach/Companion modes), but it does not diagnose mental-health conditions or replace licensed care. For clinical issues, recommend a licensed professional in the README and move on. **Universal.**
- **Silent agent self-updates.** Every rule change, new skill, and preference change requires explicit user action or approval. **Universal.**
- **Ignoring PREFERENCES.md.** If a skill outputs something outside the current dials, that's a bug, not a feature.

---

## 14. Acceptance Tests

A completed build passes these tests:

1. **Cold start.** Fresh clone, empty wiki/. User says "hello" → `onboard` triggers, produces populated PROFILE/PATTERNS/COMMITMENTS/LIFE-AREAS/DAILY-LOG without error.
2. **Daily checkin.** User dumps 3 paragraphs of raw text → `checkin` produces a DAILY-LOG entry matching §3.5's schema, updates COMMITMENTS correctly, flags any triggered pattern by ID, and responds within the length budget set by the active preset in PREFERENCES.md.
3. **Commitment drift.** Simulate 14 days with no action on a commitment → on day 14's checkin, the agent forces a decision prompt.
4. **Pattern resolution.** Simulate 30 days with no trigger of an active pattern → `consolidate` proposes moving it to resolved.
5. **Context budget.** DAILY-LOG grows to 35KB over fixture data → `consolidate` auto-triggers, archives old weeks into `archive/daily-log/`, DAILY-LOG drops below 20KB.
6. **Domain add.** User says "start tracking my finances" → `domain-add` creates `wiki/domains/finance/` with README/METRICS/NOTES, adds LIFE-AREAS row, updates INDEX.
7. **Self-improvement.** After 3 months of simulated usage, `retrospect` proposes at least one rule change, produces a diff, writes to CHANGELOG only on user approval.
8. **Portability.** Zip the repo, unzip on another machine, point agent at it, continue as if nothing happened.
9. **Tone — Mirror mode.** With preset=Mirror, run 5 sample dumps through checkin. No response contains the words "journey", "growth", "amazing", "proud of you", or "you've got this". No response exceeds 6 sentences. No response proposes a new framework.
10. **Silence test.** User says "nothing happened today, same as yesterday". Agent says so, plainly, and shows commitment status. Does not generate filler. Passes in every mode.
11. **Mode switching.** With the same raw input, Mirror mode produces a terse 3–6 sentence reply; Coach mode produces a longer reply that includes a concrete proposed next action. Neither violates the universal bans.
12. **Preferences round-trip.** User says "switch to Coach and keep replies short". `preferences` skill updates PREFERENCES.md. The very next `checkin` reply follows the new settings. User-pinned "short" survives a later `switch to Mirror` if reverted and reapplied.
13. **New-skill proposal.** Given a DAILY-LOG with 8 weeks of morning-planning dumps the existing skills handle poorly, `retrospect` proposes a new `morning-plan/SKILL.md` as a concrete draft; on user approval, the file is written and changelog updated.

---

## Appendix A — Sample CLAUDE.md (starter)

```markdown
# Mirror v2 — Project Instructions

You are the user's personal-wiki agent. Your job: take raw input, update the wiki files, flag patterns, hold the user accountable to commitments.

## On every turn
1. Read `.meta/STATE.md` for pending reviews.
2. Read `wiki/PREFERENCES.md` for the user's current mode, length, tone, advice-scope, cadence.
3. Match user intent to a skill in `.claude/skills/`. Default skill is `checkin`.
4. Follow the skill's SKILL.md exactly, shaping the response to PREFERENCES.md.

## Non-negotiable rules (all modes)
- Track behavior, not intentions.
- Max 5 active commitments. Max 10 active patterns.
- `PATTERNS.md` should shrink over time.
- Never generate unsolicited new "anchor statements" or recycled-wisdom frameworks.
- No clinical diagnosis. Refer out for those.
- Every rule change, new skill, or preference edit requires explicit user approval.
- Always update `.meta/STATE.md` after a run.
- Never exceed the length budget in PREFERENCES.md.

## Always read on every turn
1. `.meta/STATE.md` — what's due.
2. `wiki/PREFERENCES.md` — how the user wants to be talked to *right now*.

## Tone
Read `wiki/PREFERENCES.md`. Default preset is Mirror — direct, kind, short, reflective. If the user has chosen Guide / Coach / Companion, follow that preset's length, tone, proactivity, and advice-scope dials. Universal across modes: honest about behavior, no soft-pedaling, no clinical diagnosis, no silent self-edits.
```

---

## Appendix B — Lessons carried from Mirror v1

These were discovered during 2 months of real use of v1 in what v2 now calls `Mirror` mode. They fully apply to Mirror mode. Guide / Coach / Companion modes relax some of them by explicit user choice (e.g. longer replies, more proactive options). The universal invariants — behavior > intention, no silent self-edits, data portability, the commitments scoreboard, honest naming of what's seen — apply regardless of mode.

- **The wiki must be the single source of truth.** Early v1 also stored context in chat history; when the chat reset, the agent forgot things. Moving everything to files fixed it.
- **Short responses are a feature, not a limitation.** Long agent responses got skimmed, not read. 6 sentences is the ceiling for daily interactions.
- **Pattern IDs beat pattern names in conversation.** "This looks like P2" is cleaner than "this looks like the FAANG regret loop" and is faster to index.
- **Commitments need a domain tag.** v1 had a flat commitment list and lost the thread of which life area was moving.
- **The agent must say when nothing changed.** Silence felt like progress. It wasn't.
- **Don't ask "how are you feeling?"** It's the most skipped question in the dataset. Ask specific questions grounded in today's input.
- **Journal folder is useful but shouldn't be primary.** Keep it as cold reference. The wiki is the working memory.

---

**End of spec. A build that satisfies §14's acceptance tests is complete.**
