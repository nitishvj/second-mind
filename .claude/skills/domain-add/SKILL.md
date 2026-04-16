# Skill: domain-add

**Purpose:** Spin up a new life-area module with minimal friction.

**Trigger phrases:** "add health tracking", "start tracking <X>", "I want a domain
for <Y>", "track my finances", "add a <name> area".

## Always reads
1. `wiki/PREFERENCES.md`
2. `wiki/LIFE-AREAS.md`
3. `.meta/INDEX.md`

## Behavior

1. **Ask** (one at a time, skip if user already said it):
   - Name of the domain (lowercase, kebab-case suggested — e.g. `finance`,
     `deep-work`).
   - One-line purpose.
   - What metrics or observations matter. (Open-ended; 2–5 items typical.)
2. **Refuse gracefully** if the domain already exists — offer to open its files instead.
3. **Create `wiki/domains/<name>/` with three files** using these templates:

   `README.md`:
   ```markdown
   # {{Domain Name}}

   **Purpose:** {{one-line purpose}}

   **What's tracked here:** {{metrics + observations}}

   **What's NOT tracked here:** {{anything that belongs elsewhere — point to
   the right file}}

   ## Check-in hooks
   <!-- Pattern-detection hints the checkin skill uses. Examples:
   - If user mentions waking at 3am → update METRICS.md sleep row for today.
   - If user mentions FAANG/LeetCode/prep → log to NOTES.md and flag P{{n}}.
   -->
   (none yet)
   ```

   `METRICS.md`:
   ```markdown
   # {{Domain Name}} — Metrics

   **Rule:** The agent does not invent numbers. Values come from explicit mentions
   in DAILY-LOG check-ins or from direct user updates.

   | Date       | {{metric 1}} | {{metric 2}} | {{metric 3}} | Notes |
   |------------|--------------|--------------|--------------|-------|
   | YYYY-MM-DD | ...          | ...          | ...          | ...   |
   ```

   `NOTES.md`:
   ```markdown
   # {{Domain Name}} — Notes

   Reverse-chronological domain-specific observations. Newest at top.
   Age out to `NOTES-ARCHIVE.md` when size grows past ~20KB.

   ---

   (no notes yet)
   ```

4. **Add a row** to `wiki/LIFE-AREAS.md` with `Trend = Flat`, `Last Action = —`,
   `Next Action = —`, `Domain File = [name](domains/name/)`.
5. **Update `.meta/INDEX.md`** — add an entry under Domains with no active
   commitments/patterns yet.
6. **Ask:** "Any commitment to add for this domain right now? (It's fine to skip.)"
   If the user says yes and provides a specific action + deadline, hand off to the
   commitment-creation logic in `checkin` (or create the row directly, respecting
   the 5-active cap).
7. **Update `.meta/STATE.md`** (mtime only; no special field).
8. **Confirm** in one sentence per preferences: "Added <name>. You can start
   mentioning it in check-ins and I'll route to it."

## Must not

- Create duplicates. Case-insensitive name check against existing folders.
- Pre-populate METRICS.md with fake historical data.
- Create a domain for something that already fits an existing one (e.g. "sleep"
  usually belongs in `health`) without asking the user first.
