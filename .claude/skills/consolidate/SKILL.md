# Skill: consolidate

**Purpose:** Pruning, archival, deduplication. The system must shrink. Never delete —
only archive.

**Trigger:** every N days where N = `consolidation interval` in PREFERENCES.md
(default 90), OR when `wiki/DAILY-LOG.md` > 30KB, OR on demand ("consolidate",
"clean up", "archive old stuff"). Idempotent — safe to re-run.

## Always reads
1. `wiki/PREFERENCES.md`
2. `.meta/STATE.md`
3. All of `wiki/` (DAILY-LOG, PATTERNS, COMMITMENTS, LIFE-AREAS, PROFILE, domains/)
4. Most recent quarterly archive in `archive/daily-log/`

## Behavior

1. **Determine retention window** from PREFERENCES.md (`DAILY-LOG retention`,
   default 90 days).
2. **Identify DAILY-LOG entries older than retention.** Group by ISO week.
   Summarize each week into 3–5 bullets:
   - key events / concrete actions
   - commitment movement (C# status changes, completions, drops)
   - pattern triggers (P# + count)
   - trend shifts in LIFE-AREAS, if any
3. **Append** weekly summaries to the correct quarterly archive in
   `archive/daily-log/YYYY-Q{n}.md`. Create the file if it doesn't exist. Preserve
   reverse-chronological order within the quarter.
4. **Remove** the raw entries from `DAILY-LOG.md` once archived. Keep weekly-review
   sections within retention window.
5. **Archive resolved patterns.** For each pattern flagged resolved in
   `monthly-review` (user-approved), move it from `wiki/PATTERNS.md` Active to
   `archive/patterns/resolved.md` with first-observed / last-triggered / resolved-on
   dates and the evidence for resolution.
6. **Archive last year's closed commitments.** If it's past Jan 1 and the current
   year's "Completed" / "Dropped" tables in `COMMITMENTS.md` hold entries from a
   prior year, move them to `archive/commitments/completed-{{year}}.md`.
7. **Stale domains.** For any `wiki/domains/<name>/` with zero updates (no NOTES
   entries, no METRICS writes) in 90+ days, propose archival. On user approval,
   move the whole folder to `archive/domains/<name>/` and remove its LIFE-AREAS row.
8. **Rebuild `.meta/INDEX.md`** from scratch by scanning COMMITMENTS, PATTERNS, and
   domain folders. Keep under 2KB — if it grows past that, summarize.
9. **Update `.meta/STATE.md`:**
   - `last_consolidation: YYYY-MM-DD`
   - `next_consolidation_due: today + N days` (N from PREFERENCES.md)
   - `daily_log_size_bytes: <new size>`
10. **Report to user** in one short block:
    > Archived X DAILY-LOG entries (weeks A–B) to `archive/daily-log/YYYY-Qn.md`.
    > Resolved patterns: [P2, P5]. Closed commitments archived: [C3, C7].
    > Stale domains archived: [none | list]. Nothing else needs your input.

## Must not

- Delete. Only move.
- Run without checking STATE first (idempotent). If `last_consolidation` is today,
  no-op and report so.
- Summarize with flavor. Bullets, dates, IDs. No prose.
