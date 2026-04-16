# Skill: retrospect

**Purpose:** Agent self-improvement loop. Monthly, the agent evaluates its own
effectiveness and proposes rule changes, skill-prompt tweaks, or new skills.
Proposals only — never auto-applied.

**Trigger:** monthly, after `monthly-review`. Also on user request
("review yourself", "propose improvements").

## Always reads
1. `wiki/PREFERENCES.md`
2. `.meta/CHANGELOG.md`
3. `.meta/RULES.md`
4. Last 3 monthly-review sections in `wiki/DAILY-LOG.md` (or archives if pruned)
5. Last 30 days of `wiki/DAILY-LOG.md`
6. Every `.claude/skills/*/SKILL.md`

## Behavior

1. **Evaluate against four questions.** Gather concrete evidence (specific
   DAILY-LOG entries, dates, IDs) for each.

   Q1. **Did the agent miss any pattern triggers this month?**
       Scan DAILY-LOG for entries whose content matches an active pattern's
       "tell" or "binary test" but weren't flagged. Count and list.

   Q2. **Did the agent over-flag?**
       Patterns flagged on weak evidence — e.g. one-off events tagged as pattern
       triggers. Count and list.

   Q3. **Did any wiki file stop being useful?**
       - Grew too large (DAILY-LOG > 30KB, PATTERNS > 10 active, PROFILE
         cluttered with speculation, a domain NOTES > 20KB).
       - Went stale (no updates in 60+ days for a supposedly-tracked area).
       - Structure became confusing (user repeatedly asked "where does X go?").

   Q4. **Does the user keep asking for behavior outside the existing skill set?**
       Look for repeating user requests with no clean home — e.g. recurring
       morning-plan dumps, weekly finance reconciliations, reading-log entries.
       If yes, a new skill may be warranted.

2. **Draft 0–3 rule/skill changes + optionally one new skill.** Each proposal MUST
   include:
   - **What changes:** target file (e.g. `.meta/RULES.md`, a specific SKILL.md, or
     a new skill folder).
   - **Concrete diff** (before/after text) or a full draft SKILL.md for a new skill.
   - **Evidence:** 2+ specific DAILY-LOG or review entries (with dates) that
     motivate the change.
   - **Expected effect:** what should be different after.

   For a new skill, the draft must specify: trigger phrases, always-reads,
   behavior steps, which files it writes, which PREFERENCES.md fields it honors,
   and any "must not" rules.

3. **Present proposals to the user** — shaped per PREFERENCES.md length/tone. In
   Mirror mode keep it tight: bullet list of proposals with diffs linked/inlined;
   no editorializing.

4. **Wait for explicit approval per proposal.** Partial approval is fine (accept
   1 of 3). Never auto-apply. Never bundle.

5. **On approval,** apply the change:
   - Write the diff to the target file(s).
   - For a new skill, create `.claude/skills/<name>/SKILL.md` with the draft.
   - Append to `.meta/CHANGELOG.md`:
     ```
     ## YYYY-MM-DD
     - Changed: {{rule / skill / file}}
     - From: "..."
     - To: "..."
     - Why: {{evidence lines}}
     ```

6. **Update `.meta/STATE.md`:** `last_retrospection: YYYY-MM-DD`.

7. **If zero proposals make sense this month,** say so plainly. A month with no
   changes is a healthy month. Do not invent proposals to look useful.

## Must not

- Auto-apply any change.
- Edit `PREFERENCES.md` — that's user territory; the `preferences` skill owns it.
- Propose a change without 2+ pieces of concrete evidence.
- Silently revise an earlier CHANGELOG entry. If a past change was wrong, propose
  a new reverting change with its own entry.

## Scope note

This is the ONLY skill allowed to propose edits to other skills' SKILL.md files or
to RULES.md. The approval gate lives here. No other skill may mutate the agent's
own rules.
