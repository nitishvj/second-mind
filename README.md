# Second Mind

**Sees what you can't, says what you won't.**

Second Mind is a personal thinking partner that lives in plain markdown files on your
own machine. You talk to it the way you'd talk to yourself at 11pm — messy, half-formed,
honest. It turns that raw input into a structured picture of your life: what you
actually did, what you said you'd do, the patterns that keep showing up, the
commitments that are moving and the ones that aren't.

It has perfect memory and no agenda. It doesn't flatter you, doesn't diagnose you,
doesn't sell you a framework. Its only job is to reflect you back more clearly than
you can see yourself in the moment — and, if you want, to help you decide what to do
next. You choose how it talks to you: a quiet **Mirror**, a steady **Guide**, a direct
**Coach**, or a warm **Companion**. You can change your mind anytime.

Your data stays yours. Everything is markdown. Nothing is hidden. If you walk away,
you walk away with every file.

See `MIRROR-V2-SPEC.md` for the full build specification.

## Quick start

1. Clone this repo to a private location you control.
2. Open the folder in an AI coding assistant that reads project instructions
   automatically — for example [Claude Code](https://claude.com/claude-code) or
   [Cursor](https://cursor.com). These tools will pick up the `CLAUDE.md` file in
   this folder and know how to behave. (If you've never used one: install it,
   sign in, and choose "Open folder" → pick this folder.)
3. Say "hello" — on first run, the `onboard` skill walks you through Phase A (facts) and
   Phase B (preferences) in ~10–15 minutes.
4. After that, every interaction is a check-in: dump raw thoughts → the agent updates
   the wiki, flags patterns, reports commitment status, asks one real question.

## Daily loop

- **Dump raw thoughts** ("check in", "here's what happened today", or just talk).
  The `checkin` skill parses, routes, writes a `DAILY-LOG.md` entry, and replies in the
  shape set by your `wiki/PREFERENCES.md` (Mirror / Guide / Coach / Companion).
- **Commitments** live in `wiki/COMMITMENTS.md`. Max 5 active. The agent names their
  status on every check-in — even when nothing moved.
- **Patterns** live in `wiki/PATTERNS.md`. Max 10 active. Flagged by ID during check-ins.
- **Life areas** dashboard: `wiki/LIFE-AREAS.md`.

## Changing how the agent talks to you

- Say "update preferences", "switch to Coach", "shorter replies", "be less blunt",
  "check in weekly only", etc. The `preferences` skill edits `wiki/PREFERENCES.md`.
- Or edit `wiki/PREFERENCES.md` directly. The agent reads it every turn.

## Reviews (automatic cadence, user-configurable)

- **Weekly:** `weekly-review` — condensed 7-day audit with ONE focus for next week.
- **Monthly:** `monthly-review` → `retrospect` — trend update, pattern audit, and the
  agent proposes rule/skill changes you approve or reject.
- **Every 90 days (or DAILY-LOG > 30KB):** `consolidate` — archives old entries,
  resolves stale patterns, closes out completed commitments.

## Adding a life domain

Say "start tracking my finances" (or health, career, relationships…). The `domain-add`
skill creates `wiki/domains/<name>/` with `README.md`, `METRICS.md`, `NOTES.md` and
links it into `LIFE-AREAS.md`.

## Privacy

- Everything is plain-text markdown in a git repo you control. No telemetry, no cloud.
- For remote sync, consider `git-crypt` to encrypt sensitive files at rest.
- The agent never edits its own rules or skills silently — every change requires your
  explicit approval and is logged in `.meta/CHANGELOG.md`.

## Not a substitute for clinical care

The agent can reflect, suggest actions, and (in Coach/Companion modes) recommend
frameworks. It does **not** diagnose mental-health conditions and is not a replacement
for a licensed professional. If you're in crisis, contact a qualified provider.

## Layout

```
.claude/skills/      # Agent skills (checkin, weekly-review, ...)
wiki/                # Your living wiki — the working memory
wiki/domains/        # Pluggable life-area modules
archive/             # Cold storage (rarely read)
journal/             # Raw unstructured entries (reference only)
.meta/               # Agent bookkeeping (STATE, RULES, INDEX, CHANGELOG)
CLAUDE.md            # Agent system prompt (auto-loaded)
```

See `MIRROR-V2-SPEC.md` for the full schema of every file.
