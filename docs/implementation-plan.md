# Amine MVP Implementation Plan

## Goal

- Build the Amine MVP as a thin end-to-end product.
- The MVP proves:

```text
capture -> note -> explicit breakdown -> approve tasks -> sync to Google Calendar
```

## Build order decision

- Start with **backend contracts first**.
- Do not build the full backend first.
- Do not build the full app first.

Reason:

- The app needs stable data shapes.
- The backend needs real UI pressure.
- Mock functions let us move fast without blocking on LLM and Google setup.
- AtomiCloud backend first avoids a later Supabase Auth/backend migration.

## Repo sequence

1. `amine.neon`
   - Flutter mobile app.
   - Already scaffolded.

2. `amine.zinc`
   - Backend/API home.
   - Create next.
   - Use the AtomiCloud backend stack.
   - Use .NET API endpoints.
   - Use Postgres migrations.
   - Use Logto JWT validation.

3. `amine.argon`
   - Web frontend.
   - Not needed for MVP.

## Phase 1: Backend contracts

Deliverables:

- `amine.zinc` repo.
- .NET API shell.
- Local Postgres/dev database setup.
- Database migrations.
- Logto JWT validation.
- Mock API endpoints.

Tables:

- `folders`
- `notes`
- `note_segments`
- `tasks`
- `google_tokens`

Endpoints:

- `create-note`
- `auto-title`
- `smart-merge`
- `breakdown`
- `sync-gcal`

Important rule:

- Mock responses first.
- Real LLM and Google Calendar come later.

## Phase 2: Flutter local UI

Deliverables:

- Notes index.
- Folder list.
- Default `scratch` folder.
- New note screen.
- Typed capture.
- Note detail screen.
- `Break Down` button.
- Task review screen.

Behavior:

- User can capture by typing.
- Note saves immediately.
- Breakdown only happens after button press.
- User can accept or reject tasks.

## Phase 3: Flutter to backend wiring

Deliverables:

- Logto auth wiring.
- API client.
- Create note through backend.
- List notes from backend.
- Open note from backend.
- Call mock `auto-title`.
- Call mock `smart-merge`.
- Call mock `breakdown`.

Goal:

- Full app flow works with fake intelligence.

## Phase 4: Voice capture

Deliverables:

- On-device speech-to-text.
- Save transcript as a note segment.
- Same flow as typed capture.

Rule:

- Voice and typed text must share the same note pipeline.

## Phase 5: Real LLM functions

Deliverables:

- Real `auto-title`.
- Real `smart-merge`.
- Real `breakdown`.
- JSON schema validation.
- Basic failure handling.

Rule:

- LLM output is a draft.
- User approval is still required.

## Phase 6: Google Calendar sync

Deliverables:

- Google OAuth.
- Server-side token storage.
- Create calendar events from accepted tasks.
- Store `gcal_event_id`.

Rule:

- Phone never stores Google refresh tokens.
- Phone never stores LLM API keys.

## Phase 7: Widget MVP

Deliverables:

- iOS home-screen widget deep link.
- iOS lock-screen widget deep link.
- App opens into capture mode.

Out of scope:

- Background recording from widget.
- Apple Watch capture.
- Siri capture.
- Share sheet.

## First concrete next step

- Create `amine.zinc`.
- Add backend contracts:
  - .NET API shell
  - Logto auth validation
  - Postgres schema
  - migrations
  - mock endpoints
  - README

## Completion criteria for MVP

- User can create a note by typing.
- User can create a note by speaking.
- New notes land in `scratch`.
- App suggests a title after capture.
- App can suggest a merge after capture.
- User can press `Break Down`.
- App returns task drafts.
- User can accept/reject tasks.
- Accepted tasks sync to Google Calendar.
- Basic widget deep link opens capture mode.
