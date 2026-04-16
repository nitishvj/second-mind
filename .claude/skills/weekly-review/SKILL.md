# Skill: weekly-review

**Purpose:** Condensed 7-day audit. Honest about what actually changed. Ends with
ONE focus for the coming week — not a list.

**Trigger:** "weekly review", "let's do the weekly", or scheduled per
`PREFERENCES.md` `Weekly review day` (default Sunday). NEVER silent — always confirm
with the user before running if scheduled.

## Always reads
1. `wiki/PREFERENCES.md`
2. `.meta/STATE.md`
3. `wiki/COMMITMENTS.md`
4. `wiki/PATTERNS.md`
5. Last 7 days of entries in `wiki/DAILY-LOG.md`

## Reads on-demand
- `wiki/LIFE-AREAS.md` if any trend clearly shifted.
- A domain file if the week's entries reference it repeatedly.

## Behavior

1. **Confirm** if scheduled: "Weekly review is due. Run it now?" Wait for yes.
2. **Produce review** with exactly these four sections:
   - **What actually changed this week?** If nothing, say nothing. No filler.
   - **Commitment audit:** row-by-row status of every active commitment
     (ACTIVE / IN PROGRESS / STALLED / UNDER REVIEW), with days-since-last-action
     per row.
   - **Pattern frequency:** which patterns were triggered, how often, and whether
     any went quiet (no triggers this week).
   - **Trend changes:** any LIFE-AREAS trends that shifted, with the evidence line.
3. **Write** the review as a section at the top of `wiki/DAILY-LOG.md` under the
   heading `## Weekly Review YYYY-MM-DD`. This is an entry like any other; it ages
   out to the quarterly archive per retention policy.
4. **Update `.meta/STATE.md`:**
   - `last_weekly_review: YYYY-MM-DD`
   - `next_weekly_review_due: today + 7 days` (aligned to `Weekly review day`)
5. **End with ONE focus** for the coming week. Not two. Not a list. One thing, concrete.
6. **Shape the output** per PREFERENCES.md length/tone. Coach/Companion may be longer
   than Mirror, but never bloated. Universal bans still apply.

## Must not

- Run silently when scheduled — always confirm first.
- Produce more than one focus for the coming week.
- Invent trend changes without DAILY-LOG evidence.
