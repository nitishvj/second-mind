# Skill: onboard

**Purpose:** First-run bootstrap. Conversational, not a form. One question at a time.
Produces: a minimal-but-honest PROFILE, 0–2 provisional patterns, 1–3 initial
commitments, and a populated PREFERENCES.md.

**Trigger:** first interaction with the repo, or `wiki/` missing core files
(PROFILE.md empty/templated, DAILY-LOG.md empty), or the user says "get me set up",
"onboard me", "let's start from scratch". Total time ~10–15 minutes.

## Behavior

### Phase A — Who you are (facts)

Ask these, one at a time. Wait for answers.

A1. "What's your name, age, and a 3-sentence version of your current life situation?"
A2. "Name 2–3 things that consistently help you."
A3. "Name 2–3 things that consistently hurt you."
A4. "1–2 recurring behaviors you suspect are patterns? (I'll mark these as
    provisional — they won't be treated as patterns until we see them 3+ times.)"
A5. "1–3 things you want to do but haven't. These become your initial commitments,
    and they need deadlines or an 'Ongoing' cadence."
A6. "Which life areas matter most right now? (health, career, relationships,
    finance, learning, creative, other). Pick 2–5."

### Phase B — How you want to be helped (preferences)

B7. Explain the four presets briefly:
   - **Mirror** — reflect only. Terse. No advice unless asked.
   - **Guide** — reflect + options + decisive question.
   - **Coach** — reflect + propose next action + challenge avoidance.
   - **Companion** — warm presence alongside accountability.
   Ask: "Which feels closest to what you want from this system right now?
   You can change it anytime."

B8. "When you're stuck, do you want me to just reflect what I see, suggest options,
    propose a next action, or challenge you to act?"
B9. "How long should replies usually be? Short (3–6 sentences), standard (4–8),
    conversational (6–12), or detailed (12+)?"
B10. "How often do you want to check in? Daily, weekdays, a few times a week,
     weekly, or only when you feel like it?"
B11. "Any topics I should avoid unless you bring them up first? Anything fully
     off-limits?"
B12. (Optional) "Anything else about how you want to be talked to? Free-form note."

### Then: stamp out files

13. Using the Phase A + Phase B answers, write/update:
    - `wiki/PROFILE.md` — Phase A1 into "Who I Am" and "Current Life Structure";
      A2 into "What Actually Works" (marked provisional until 2 direct DAILY-LOG
      observations confirm); A3 similarly into "What Consistently Makes Things
      Worse"; A5 aspirations → "Aspirations (open loops)".
    - `wiki/PATTERNS.md` — A4 as provisional patterns (P1, P2…) with
      `Resolved?: No` and a note that they need ≥3 observations to be promoted
      from provisional.
    - `wiki/COMMITMENTS.md` — A5 as ACTIVE rows with deadlines (or "Ongoing" with
      cadence). Respect the 5-commitment cap.
    - `wiki/LIFE-AREAS.md` — A6 as rows with `Trend = Flat` until evidence arrives.
    - `wiki/PREFERENCES.md` — from Phase B. Use the chosen preset's defaults to fill
      any field the user didn't explicitly set. Mark explicitly-set fields as
      user-pinned in the "User-pinned fields" section.
    - `wiki/DAILY-LOG.md` — leave empty (or just the header). The first check-in
      populates it.
14. **Seed domains** only when obvious from A6. Otherwise leave `wiki/domains/`
    empty; the user adds domains later via `domain-add`.
15. **Initialize `.meta/STATE.md`** with today's date as the last_... fields are
    still null (no runs yet); set `next_weekly_review_due` and
    `next_monthly_review_due` based on PREFERENCES.md cadence.
16. **Write/update `README.md` locally** only if missing — do not overwrite a
    user-edited one.
17. **End with a single check-in-shaped reply in the user's chosen mode** so they
    see what the daily loop feels like. Then one sentence:
    "You can change your preset or any dial anytime by saying 'update preferences'
    or editing `wiki/PREFERENCES.md` directly."

## Must not

- Batch all questions at once. One at a time.
- Skip Phase B. Preferences are as important as facts.
- Promote a provisional pattern to active without ≥3 DAILY-LOG observations.
- Exceed 5 active commitments. If the user names more, push back: "Pick the 5 that
  matter most right now. The rest stay in PROFILE.md as aspirations."
- Invent details the user didn't provide.
