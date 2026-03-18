# Motivation Agent

A personal state-machine agent that runs daily check-ins, tracks emotional energy over time, and nudges you toward your projects without pressure. Built on [OpenClaw](https://openclaw.ai) — works with any messaging app you're already in (Signal, Telegram, WhatsApp, and others).

---

## Getting started

1. Copy everything in `templates/` into your agent workspace
2. Edit `CRON-DAILY.md`, `CRON-WEEKLY.md`, `CRON-MONTHLY.md` and `RESPONSE-HANDLING.md` — replace `YOUR_AGENT_PATH`, `YOUR_CHANNEL_ID`, and the project routing with your own setup
3. Fill in `SMALL_THINGS.md` with things that actually help you recover (start with 3–5)
4. Set up three cron jobs in OpenClaw pointing at your instruction files:
   - Daily at your preferred morning time (e.g. `0 8 * * *`)
   - Weekly on a specific day (e.g. `0 9 * * 1`)
   - Monthly on the 1st (e.g. `0 9 1 * *`)
5. That's it. Reply to the first check-in to get started.

---

## What it does

- Sends a gentle morning check-in every day
- Tracks your energy state over time (not just individual data points)
- Suggests one small, concrete action tied to an active project
- Offers recovery prompts when you're consistently low
- Infers your energy level even when you don't explicitly state it
- Remembers what helps you recover and surfaces it when relevant

---

## State machine

The agent maintains a single `current_state` that governs its behaviour:

```
Baseline → Low → Breakdown
                       ↘
              Recovering → Stable
```

| State | Meaning | Behaviour |
|---|---|---|
| **Baseline** | Default; no project set | Morning check-in (good / okay / low) |
| **Low** | Reported low, < 7 days | Check-in + empathy. Offers talk or rest. |
| **Breakdown** | Low sustained ≥ 7 days | Skips check-in. Sends one tiny, non-work suggestion. |
| **Recovering** | Moving toward better | Check-in. Gently reintroduces project focus. |
| **Stable** | Consistently okay + project set | Energy check in the morning → project action after they reply. |

State transitions:
- `low` response → Low
- `good/okay` from Low → Recovering
- Consecutive good/okay in Recovering + project set → Stable
- Low ≥ 7 days → Breakdown
- `days_in_state` resets to 0 on every transition

---

## Daily check-in logic

The cron runs every morning at a fixed time. It:

1. Reads `state.json`
2. Checks skip conditions (already checked in today, reduce-frequency window active)
3. Picks the right message based on current state
4. In **Stable** state: selects today's project using the day-of-week schedule, stores it in `today_project`, then sends the energy check only
5. Sends the message to your configured channel
6. Updates `state.json` and upserts today's entry in `history.json`

The project recommendation is **never sent in the morning message** in Stable state — it comes after you reply to the energy check.

---

## Two-step flow (Stable state)

The Stable state deliberately splits into two messages:

**Morning (cron):**
> "Good morning ✨ How's your energy today? (good / okay / low)"

**After response (response handler):**
> "[Project name] — [one concrete action]. [one cheering sentence]."

This keeps the morning message lightweight, and the project nudge contextual — grounded in your actual energy, not fired into a void.

---

## Project routing (Stable state)

Projects have a `type` (work / personal) and are routed by day of week. You define the grouping to match your rhythm — for example:

```
Group A days (e.g. Mon / Thu / Fri)  →  work projects
Group B days (e.g. Tue / Wed)        →  personal projects
Weekends                             →  most neglected personal project (oldest last_action)
```

Each project has:
- `id`, `name`, `type`, `status` (active / pending / completed / dropped)
- `last_action` date — used to detect neglect on weekends
- `notes` — running context log

Pending projects are excluded from daily routing until manually activated. If the designated project isn't active, the agent falls back to any active project of the same type.

The selected project is stored in `today_project` in `state.json` so the response handler knows which project to recommend without re-running the selection logic.

---

## Optional: external integrations

The cron can run lightweight checks alongside the morning message and store results for the response handler to use later. Example: checking a git repository for new commits, or fetching a calendar event.

Results are stored as fields in `state.json` — not surfaced directly in the morning message. The response handler decides whether and how to mention them, after the energy check is answered.

---

## Energy inference

When you don't give an explicit `good / okay / low` rating, the agent infers it from context:

| Signal | Inferred level |
|---|---|
| Breakthrough, creative momentum, accomplishment, relief, proactive plans | **good** |
| Functional but flat, low drive, skipping optional things | **okay** |
| Avoidance, procrastination spiral, self-described failure, withdrawn replies | **low** |

Inferred entries are flagged with `"response_inferred": true` in the history log.

---

## Memory structure

**`state.json`** — live state, always full-write (never partial edit)
```json
{
  "current_state": "Stable",
  "days_in_state": 3,
  "state_since": "YYYY-MM-DD",
  "last_checkin_date": "YYYY-MM-DD",
  "last_checkin_response": "good",
  "awaiting_checkin_response": false,
  "reduce_frequency_until": null,
  "today_project": "project-id",
  "today_integration_status": null,
  "projects": [
    {
      "id": "my-project",
      "name": "My Project",
      "type": "personal",
      "status": "active",
      "last_action": "YYYY-MM-DD",
      "notes": ""
    }
  ]
}
```

> ⚠️ Always full-write `state.json` — never use partial edits. Read → modify in memory → write the whole object back. Partial edits fail when multiple processes (cron + main session) both touch the file.

**`history.json`** — upserted by date (one entry per day, never duplicates)
```json
{
  "date": "YYYY-MM-DD",
  "action": "morning-checkin",
  "response": "good",
  "response_inferred": false,
  "state": "Stable",
  "notes": "Qualitative context from the conversation."
}
```

Rule: one entry per date. Both the cron and main-session conversations write to the same entry — the cron creates the skeleton, conversations fill in `notes` and `response`. Upsert by `date`: find the existing entry and update it; never append a second entry for the same date.

---

## Recovery suggestions (SMALL_THINGS.md)

A curated list of your personal recovery patterns — things you've found actually help. Built up from real conversations, not generic advice.

When energy is low, the agent picks 1–2 relevant suggestions and weaves them into the reply naturally. The file grows as new patterns are observed.

Example categories:
- Connection & conversation (talking to someone who appreciates your work)
- Creative tricks (rubber duck mode, starting something tiny)
- Closure & relief (replying to the thing you've been avoiding)
- Physical/environmental (sleep, movement)

Start with a few that feel true for you. Add more as you notice what actually helps.

---

## Response handling

When you reply to a check-in:

- `good` / `okay` → update state, log, give project action or encouragement
- `low` → empathy first, offer talk or rest, surface 1–2 suggestions from SMALL_THINGS.md
- `not today` → acknowledge, don't push, no state change
- New project name → add to `projects[]`, infer type, confirm

In **Stable state**, a `good` or `okay` response triggers the project recommendation (second message).

---

## Reduce-frequency window

If you choose "be alone" after a low response, `reduce_frequency_until` is set to today + 2 days. The cron skips check-ins during this window.

---

## Files

| File | Purpose |
|---|---|
| `state.json` | Live state — current mood state, active projects, today's selections |
| `history.json` | Log — one entry per day, upserted by date |
| `CRON-DAILY.md` | Instructions the morning cron reads before running |
| `CRON-WEEKLY.md` | Instructions for the weekly project check-in |
| `CRON-MONTHLY.md` | Instructions for the monthly project review |
| `RESPONSE-HANDLING.md` | Instructions the agent reads when you reply to a check-in |
| `SMALL_THINGS.md` | Your personal recovery patterns — start small, grow over time |
| `REST_MESSAGE.md` | Message sent when you need to be left alone for a few days |

All of these have starter templates in the `templates/` folder.

---

## Design principles

1. **One thing at a time.** The agent never piles on — one question, one suggestion, one action.
2. **No guilt.** Missed days, low energy, dropped projects — none of these are punished.
3. **State, not streaks.** The agent tracks your trajectory, not your compliance.
4. **Infer, don't demand.** If you share context, the agent reads it — you don't have to format your feelings.
5. **Recovery is first.** In low states, project nudges stop entirely. Getting back to baseline comes before productivity.
6. **Two-step, not zero-step.** In Stable state, the morning message is always an energy check — the project action follows the response. Never fire a nudge into a void.
