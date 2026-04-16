# Skill: monthly-review

**Purpose:** 30-day trend analysis. Updates the Monthly Snapshot in LIFE-AREAS.md,
audits patterns and commitments, proposes next month's focus, and chains into
`retrospect` (self-improvement).

**Trigger:** "monthly review", or scheduled per `PREFERENCES.md` `Monthly review day`
(default last day of month). Confirms before running if scheduled.

## Always reads
1. `wiki/PREFERENCES.md`
2. `.meta/STATE.md`
3. `wiki/COMMITMENTS.md`
4. `wiki/PATTERNS.md`
5. `wiki/LIFE-AREAS.md`
6. Last 4 weekly-review sections in `wiki/DAILY-LOG.md`

## Reads on-demand
- DAILY-LOG raw entries only for anomalies (a week with no review, a huge spike in
  pattern triggers, a commitment completion/drop the weekly reviews glossed over).

## Behavior

1. **Confirm** if scheduled.
2. **Update `LIFE-AREAS.md` Monthly Snapshot History** with a new section for the
   month. <= 5 bullets. Template:
   ```
   ### {{Month Year}}
   - Biggest win: ...
   - Biggest concern: ...
   - Pattern activity: ...
   - Commitments closed: ...
   - Overall: ...
   ```
3. **Pattern audit.** For each active pattern:
   - If `Last triggered` is > 30 days ago → propose moving to resolved.
   - Present the list; wait for user approval. Approved patterns are marked for
     archival at the next `consolidate` run (record in `.meta/STATE.md` if needed).
4. **Commitment audit.** For each active commitment:
   - If stalled 14+ days → force a decision (do it, set a new concrete deadline,
     mark UNDER REVIEW, or DROP with reason). Write the outcome back to
     `COMMITMENTS.md`.
5. **Propose next month's focus.** At most ONE new commitment to add. Often zero.
   The scoreboard tells the story.
6. **Update `.meta/STATE.md`:**
   - `last_monthly_review: YYYY-MM-DD`
   - `next_monthly_review_due: (last day of next month, or user's day)`
7. **Chain into `retrospect`** (the self-improvement skill): offer to run it now.
   Do not auto-run without user confirmation.
8. **Then chain into `consolidate`** if it's also due or DAILY-LOG > 30KB.

## Must not

- Propose more than one new commitment.
- Silently archive a pattern — always propose and await approval.
- Skip the commitment-drift decision. 14+ days stalled is non-negotiable.
