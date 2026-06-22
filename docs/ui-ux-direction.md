# Amine UI/UX Direction

## Design reference

- Reference mood: HEYTEA GO.
- Do not copy HEYTEA directly.
- Use the same kind of clarity:
  - clean white surfaces
  - strong black text
  - soft warm accent
  - clear categories
  - one obvious next action

## Product translation

HEYTEA:

```text
want drink -> customize -> pay -> pickup
```

Amine:

```text
messy idea -> capture -> note -> break down -> approve tasks -> sync
```

## Visual tone

- Direction: **HEYTEA clean**.
- Minimal, but not empty.
- Quiet enough for thinking.
- Clear enough for fast capture.

## Palette

- `ink`: `#161616`
- `paper`: `#FFFFFF`
- `surface`: `#F7F6F2`
- `line`: `#E8E2D6`
- `accent`: `#D8A84F`
- `accentSoft`: `#FFF1C9`
- `muted`: `#8A857A`

Rules:

- Use mostly `paper`, `ink`, and `surface`.
- Use `accent` only for primary actions and selected states.
- Avoid heavy gradients.
- Avoid bright productivity blue/purple.

## Typography

- Use clean sans-serif system font first.
- Keep text compact and readable.
- No huge marketing hero type inside the app.
- Use strong weight for note titles.
- Use muted small labels for metadata.

## Layout principle

- The app should feel like ordering clarity, not a blank notebook.
- Every screen has one main job.
- User should always know:
  - where the note lives
  - whether it has been broken down
  - what the next action is

## Home screen

Decision:

- Use **folder rail + note list**.

Mobile layout:

```text
┌─────────────────────────────┐
│ Amine                 search │
├────────┬────────────────────┤
│scratch │  note title        │
│work    │  short preview     │
│ideas   │  status chips      │
│        │                    │
│        │  note title        │
│        │  short preview     │
├────────┴────────────────────┤
│ type an idea...        mic  │
└─────────────────────────────┘
```

Rules:

- `scratch` appears first.
- Folder rail is compact.
- Note list is the main surface.
- Capture input is always visible at the bottom.
- Mic is inside the capture input.

## Capture

Decision:

- Use **text box always visible + mic inside**.

Behavior:

- User can type immediately.
- User can tap mic immediately.
- Capture does not ask for folder first.
- New notes save to `scratch`.
- Save note first, then run title/merge suggestions.

Capture states:

- empty
- typing
- recording
- saving
- saved
- title suggested
- merge suggested

Copy:

- Placeholder: `Capture an idea`
- Save action: `Save`
- Recording label: `Listening`

## Note detail

Layout:

```text
┌─────────────────────────────┐
│ back        folder: scratch │
│ Note title                  │
│ Title suggested             │
│                             │
│ Raw note text               │
│                             │
│ [ Break Down ]              │
│                             │
│ Tasks appear here           │
└─────────────────────────────┘
```

Rules:

- Raw note is readable first.
- `Break Down` is explicit.
- Never auto-breakdown.
- Title suggestion is visible but not blocking.
- Merge suggestion appears after capture only.

## Smart merge suggestion

Use a small inline banner.

Example:

```text
Looks related to "Investor pitch"
[Add there] [Keep separate]
```

Rules:

- Never ask before capture.
- Only show after capture.
- Only show when match is strong.
- Dismissible.

## Breakdown result

- Task cards should feel like HEYTEA order rows.
- Each task row has:
  - accept checkbox
  - title
  - detail
  - duration
  - suggested time

Layout:

```text
☐ Clarify the pitch
  Define target user and success criteria
  30 min · Tomorrow 10:00

☑ Draft first action plan
  Write the concrete sequence of steps
  60 min · Tomorrow 11:00
```

## Sync flow

- Sync is the checkout moment.
- Bottom sticky action appears when at least one task is accepted.

Copy:

- `Sync to Calendar`
- `2 tasks selected`

## Navigation

- Keep navigation shallow.
- MVP screens:
  - Home
  - Note detail
  - Task review inside note detail

Avoid for MVP:

- bottom tab bar
- complex settings
- dashboard
- calendar view
- analytics

## Component rules

- Cards:
  - small radius
  - light border
  - no nested cards
- Buttons:
  - one primary per screen
  - accent background for primary
  - icon buttons for mic/search/back
- Chips:
  - use for folder, title state, breakdown state
- Empty state:
  - short and action-focused

## MVP implementation order

1. Theme tokens.
2. Static home screen.
3. Static note detail.
4. Static task review.
5. API client.
6. Real data from `amine.zinc`.
7. Capture input.
8. Mock breakdown rendering.

## Explicit decisions

- Visual tone: HEYTEA clean.
- Home layout: folder rail + note list.
- Capture: text box always visible, mic inside.
- Breakdown: explicit button.
- Task sync: bottom sticky checkout action.
