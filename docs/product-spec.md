# LLM Capture Todo App Spec

## One-line pitch

- A frictionless place to capture messy ideas.
- The app stores them as notes.
- The user can later press a button to break a note into tasks.
- Accepted tasks can sync to Google Calendar.

## Product shape

- The app is not mainly a task manager.
- The app is the user-facing capture and planning layer.
- Downstream tools can include:
  - Google Calendar
  - Obsidian
  - Linear
  - Jira
  - ClickUp
- Obsidian is not the main competitor.
- Obsidian can be a downstream destination.

## MVP goal

- Prove this loop:

```text
capture idea -> save as note -> user presses Break Down -> tasks -> approve -> sync to Google Calendar
```

## Platform

- App: Flutter
- Target: phone-first
- First platforms:
  - iOS
  - Android
- Backend: AtomiCloud `amine.zinc`
- Auth: Logto
- MVP adapter: Google Calendar

## Core principles

- Capture must be fast.
- Capture must not ask too many questions first.
- The user can speak or type.
- Notes are saved before LLM work finishes.
- Breakdown is never automatic.
- Breakdown only runs when the user presses a button.
- User stays in control before anything syncs.

## Home screen

- The home screen is an index of notes.
- Notes are grouped by folders.
- Default folder:
  - `scratch`
- New captures go to `scratch` first.
- Users can create folders.
- Users can move notes between folders.

## Capture inputs

- In-app text input.
- In-app voice input.
- Home-screen widget.
- Lock-screen widget.

## Typing flow

```text
open app -> type idea -> save note -> auto-title -> maybe suggest merge
```

## Voice flow

```text
open app -> tap mic -> speak -> stop -> save note -> auto-title -> maybe suggest merge
```

## Widget flow

- User taps widget.
- App opens directly into capture mode.
- The simple MVP version opens the app and starts the normal capture flow.
- The widget does not need to record in the background for MVP.

```text
widget tap -> deep link -> Flutter app opens -> capture mode
```

## On-device STT

- STT means speech-to-text.
- On-device STT means the phone converts speech to text locally.
- Use it for fast live capture.
- Benefits:
  - faster
  - cheaper
  - better privacy
  - can work with limited network
- Later option:
  - Whisper for long messy rambles

## Auto-title

- Auto-title runs after capture.
- The note appears immediately, even before the title is ready.
- Temporary title:
  - `Untitled`
- LLM then suggests:
  - note title
  - optional folder
- User can approve or reject the title.

```text
capture -> save as Untitled -> LLM suggests title -> user accepts or edits
```

## Smart merge

- The app should not ask "new note or append?" before capture.
- Capture stays uninterrupted.
- After the user is done, the LLM checks if the note matches an existing note.
- If there is a strong match, show a suggestion.

```text
new capture -> saved in scratch -> LLM checks related notes
```

If matched:

```text
"Add this to 'Pitch deck'?" -> Merge / Keep separate
```

## Direct append

- If the user opens an existing note first, capture appends to that note.
- No merge question is needed.

```text
open note -> tap mic or type -> append to this note
```

## Note detail screen

- Shows:
  - title
  - raw note text
  - folder
  - approved title state
  - breakdown state
- Main action:
  - `Break Down`
- Breakdown is explicit.
- User must press the button.

## Breakdown flow

```text
open note -> press Break Down -> LLM creates tasks -> user edits -> user accepts -> sync to GCal
```

## Breakdown behavior

- The LLM should handle messy notes.
- It should understand:
  - rambles
  - self-corrections
  - "scratch that"
  - unclear order
- It should output:
  - short plan summary
  - tasks
  - durations
  - suggested calendar times
  - dependencies
- Tasks should be actionable.
- Tasks should not be vague themes.

## User control after breakdown

- User can:
  - accept task
  - reject task
  - edit task
  - reorder task
  - change duration
  - change suggested time
- Only accepted tasks sync.

## Google Calendar sync

- Each accepted task becomes a calendar event.
- The event should include:
  - title
  - detail
  - start time
  - duration
- Google OAuth tokens stay on the backend.
- The phone should not hold API secrets.
- Google OAuth is separate from app login.
- Logto identifies the app user.
- Google OAuth grants calendar permission.

## MVP architecture

```text
Flutter app
  -> Logto login
  -> amine.zinc API
  -> AtomiCloud Postgres
  -> LLM provider
  -> Google Calendar API
```

## Backend responsibilities

- Validate Logto JWTs.
- Use the Logto `sub` claim as the user identity.
- Store product data in Postgres.
- Run auto-title.
- Run smart merge.
- Run breakdown.
- Sync accepted tasks to Google Calendar.
- Secret storage

## Auth model

- Logto is the app identity provider.
- `amine.neon` signs in with Logto.
- `amine.neon` sends the Logto access token to `amine.zinc`.
- `amine.zinc` validates the JWT.
- `amine.zinc` stores user-owned rows by Logto user id.
- Google OAuth is only for calendar access.
- Google refresh tokens stay server-side.

## Secrets

- Keep these server-side:
  - LLM API key
  - Google client secret
  - Google refresh tokens

## Data model

### folders

- `id`
- `user_id` from Logto `sub`
- `name`
- `created_at`
- `updated_at`

Default row:

- `name = scratch`

### notes

- `id`
- `user_id`
- `folder_id`
- `title`
- `raw_text`
- `title_source`
- `title_approved`
- `breakdown_status`
- `created_at`
- `updated_at`

Possible `title_source`:

- `user`
- `llm`
- `untitled`

Possible `breakdown_status`:

- `not_started`
- `running`
- `done`
- `failed`

### note_segments

- `id`
- `note_id`
- `source`
- `text`
- `created_at`

Possible `source`:

- `typed`
- `voice`
- `widget`
- `merge`

### tasks

- `id`
- `note_id`
- `title`
- `detail`
- `duration_minutes`
- `suggested_start`
- `priority`
- `depends_on`
- `accepted`
- `gcal_event_id`
- `created_at`
- `updated_at`

Possible `priority`:

- `low`
- `medium`
- `high`

## Auto-title prompt

Use a small fast model.

System:

```text
You name captured notes.
Return a short useful title.
Also suggest a folder only when the match is clear.
Do not be clever.
Do not add quotes.
```

User:

```text
Existing folders:
{{folder_list}}

Captured note:
{{raw_text}}
```

Expected JSON:

```json
{
  "title": "Short title",
  "suggested_folder": "folder name or null"
}
```

## Smart merge prompt

Use a small fast model.

System:

```text
You decide if a new captured note should be merged into an existing note.
Only suggest a merge when the relationship is strong.
If unsure, return no match.
The user should not be bothered with weak suggestions.
```

User:

```text
New captured note:
{{raw_text}}

Existing notes:
{{candidate_notes}}
```

Expected JSON:

```json
{
  "should_suggest_merge": true,
  "target_note_id": "note id or null",
  "reason": "short reason"
}
```

## Breakdown prompt

Use a stronger reasoning model.

System:

```text
You turn a messy spoken-or-typed note into a concrete schedulable plan.

Input reality:
- The note may be rambly.
- The note may include self-corrections.
- The user may say things like "scratch that" or "actually do this first".
- Honor the user's latest intent.
- Drop abandoned ideas silently.

Your job:
- Create the smallest useful set of tasks.
- Prefer 3 to 7 tasks.
- Do not pad the plan.
- Each task must be something a person can sit down and do.
- Do not create vague themes.
- Add dependencies only when truly needed.

Scheduling:
- Each task needs a realistic duration.
- Use common blocks like 15, 30, 45, 60, or 90 minutes.
- Do not use durations below 15 minutes.
- Suggest calendar times during sensible working hours.
- Respect dependencies.
- Spread large plans across days if needed.

Style:
- Task titles should be short and action-based.
- Details should be useful and specific.
- Do not invent scope the user did not imply.
- Smaller and real is better than big and impressive.

Current datetime:
{{current_datetime}}

Timezone:
{{timezone}}
```

User:

```text
Note title:
{{note_title}}

Note text:
{{note_text}}
```

Expected JSON:

```json
{
  "plan_summary": "Short summary of the plan.",
  "tasks": [
    {
      "id": 1,
      "title": "Draft investor one-pager",
      "detail": "Write the first version with problem, solution, target user, and next step.",
      "duration_minutes": 60,
      "suggested_start": "2026-06-23T10:00:00+08:00",
      "priority": "high",
      "depends_on": []
    }
  ]
}
```

## Breakdown JSON schema

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "plan_summary": {
      "type": "string"
    },
    "tasks": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "integer"
          },
          "title": {
            "type": "string"
          },
          "detail": {
            "type": "string"
          },
          "duration_minutes": {
            "type": "integer"
          },
          "suggested_start": {
            "type": "string",
            "format": "date-time"
          },
          "priority": {
            "type": "string",
            "enum": ["low", "medium", "high"]
          },
          "depends_on": {
            "type": "array",
            "items": {
              "type": "integer"
            }
          }
        },
        "required": [
          "id",
          "title",
          "detail",
          "duration_minutes",
          "suggested_start",
          "priority",
          "depends_on"
        ]
      }
    }
  },
  "required": ["plan_summary", "tasks"]
}
```

## MVP scope

Included:

- Flutter mobile app shell
- Logto auth
- Notes index
- Folders
- Default `scratch` folder
- Type capture
- Voice capture
- Home-screen widget deep link
- Lock-screen widget deep link
- Auto-title after capture
- Smart merge suggestion after capture
- Explicit breakdown button
- Task approve/reject/edit
- Google Calendar sync

Not included:

- Multiple downstream adapters
- Obsidian sync
- Linear sync
- Jira sync
- ClickUp sync
- Bidirectional sync
- Unified task dashboard
- Apple Watch capture
- Background recording from widget
- Siri capture
- Share sheet
- Whisper long-ramble mode

## Future ideas

- Apple Watch capture.
- Capture from other devices.
- AirPods or Siri capture.
- Action Button capture.
- Control Center quick capture.
- Share sheet ingest.
- Whisper for long rambles.
- Obsidian export or sync.
- Linear adapter.
- Jira adapter.
- ClickUp adapter.
- Bidirectional sync.
- Unified view across tools.
- Auto-clustering notes.

## Open questions

- Should task scheduling use calendar availability later?
- Should the first version support only Google login?
- Should folder suggestions move notes automatically or only after approval?
- Should re-running breakdown replace old tasks or create a new version?

## MVP default answers

- Do not check calendar availability yet.
- Use Google login if it speeds up Google Calendar integration.
- Folder moves need user approval.
- Re-running breakdown replaces old draft tasks unless tasks were already synced.
