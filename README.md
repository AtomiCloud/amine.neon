# amine.neon

Cross-platform mobile app for the AtomiCloud `amine` product.

Amine is a frictionless capture app for messy ideas:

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
