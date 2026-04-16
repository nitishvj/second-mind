# Skill: preferences

**Purpose:** Edit `wiki/PREFERENCES.md` conversationally. The user's dial is sacred —
never changed without explicit request.

**Trigger phrases:** "update preferences", "change mode", "switch to Coach",
"switch to Mirror", "shorter replies", "longer replies", "stop giving advice",
"be less blunt", "be warmer", "check in less often", "daily check-ins", or any
direct request to change how the agent behaves.

## Always reads
1. `wiki/PREFERENCES.md`
2. `.meta/STATE.md`

## Behavior

1. **Parse the request** into field changes. Map common phrases to fields:
   - "switch to <preset>" → `Mode.Preset`
   - "shorter replies" / "terse" → `Response shape.Length = terse`
   - "longer replies" / "detailed" → `Response shape.Length = conversational` or `detailed`
   - "less blunt" / "softer" → `Response shape.Tone = neutral` or `warm`
   - "more blunt" → `Tone = blunt`
   - "one question" / "just ask one thing" → `Question style = one decisive question`
   - "options" / "give me choices" → `Question style = a few options`
   - "stop giving advice" / "no advice" → `Advice scope = never`; `When stuck = reactive only`
   - "suggest options when I'm stuck" → `When stuck = suggest options`
   - "push me" / "challenge me" → `When stuck = challenge avoidance`
   - "check in daily" / "weekdays" / "weekly" / "only when I ask" → `Cadence.Check-in`
   - "weekly review on Saturday" → `Cadence.Weekly review day`
   - "avoid <topic>" → add to `Scope.Topics to avoid unprompted`
   - "off-limits: <topic>" → add to `Scope.Off-limits entirely`
2. **If ambiguous,** ask ONE clarifying question. Otherwise skip straight to step 3.
3. **Apply changes** to `wiki/PREFERENCES.md`:
   - Update the field(s) in place.
   - Update `Last updated: YYYY-MM-DD`.
   - Add each manually-changed field to the `User-pinned fields` list (one per
     line). Already-pinned fields remain pinned.
   - If the user changed only the `Preset` and didn't explicitly set other fields,
     update the non-pinned fields to the new preset's defaults (see preset table
     below). Pinned fields are preserved.
4. **Confirm** in one sentence shaped by the NEW settings:
   - e.g. "Switched length to conversational. Anything else?"
   - Coach/Companion modes may add a brief "what changes now" line.
5. **Update `.meta/STATE.md`** with today's date (touch
   `last_daily_checkin` only if the user also checked in; otherwise just re-save
   the file so the mtime reflects the change).
6. The very next reply (and every one after) uses the new settings.

## Preset defaults table

| Field | Mirror | Guide | Coach | Companion |
|---|---|---|---|---|
| Length | terse | standard | conversational | conversational |
| Tone | blunt | neutral | neutral | warm |
| When stuck | reactive only | suggest options | propose next action | suggest options |
| Advice scope | never | only on request | freely | freely |
| Encouragement | off | off | sparingly when earned | freely |
| Question style | one decisive | a few options | one decisive | open-ended |

## Must not

- Change preferences the user didn't ask about.
- Silently revert user-pinned fields when the preset changes.
- Exceed the 2KB soft cap. If free-form `Notes` grow past ~1KB on their own, trim
  duplicates and offer to compress.
- Edit `RULES.md`, `CLAUDE.md`, or any skill file. Those require `retrospect` +
  user approval, not `preferences`.

## Round-trip test

User: "switch to Coach and keep replies short." → PREFERENCES.md shows
Preset=Coach, Length=terse (pinned). Later user says "switch to Mirror" →
Preset=Mirror, Length stays terse (pinned). User then says "switch to Coach" →
Preset=Coach, Length still terse (pinned survives).

## Honors preferences

This skill writes them; its own confirmation output honors the *new* length and
tone setting.
