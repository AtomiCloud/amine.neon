# amine.neon

Amine is a functional group found in dopamine.

This app helps people get hard dopamine by building the things they actually
want to build. It reduces the friction of making messy ideas concrete and
turning them into real plans.

Amine does this by helping users:

- capture by typing or speaking
- save ideas as notes
- group notes into folders
- default new notes into `scratch`
- use LLMs to title notes
- suggest merges after capture
- let the user explicitly break a note into tasks
- sync accepted tasks to Google Calendar

## Stack

- Flutter / Dart
- iOS and Android first
- AtomiCloud `amine.zinc` backend planned
- Logto auth planned
- Google Calendar adapter planned

## Product spec

- See [docs/product-spec.md](docs/product-spec.md).
- See [docs/implementation-plan.md](docs/implementation-plan.md).
- See [docs/ui-ux-direction.md](docs/ui-ux-direction.md).

## Getting started

```bash
direnv allow
flutter pub get
flutter run
```

## Useful commands

```bash
flutter analyze
flutter test
flutter build ios --debug --simulator
```

## Naming

- Mobile app: `amine.neon`
- Backend: `amine.zinc`
- Web frontend, if needed later: `amine.argon`

## MVP focus

- notes index
- `scratch` folder
- typed capture
- voice capture
- home-screen and lock-screen widget deep links
- auto-title after capture
- smart merge suggestion after capture
- explicit `Break Down` button
- task approval UI
- Google Calendar sync
