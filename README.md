# Stow

Stow is a local-first capture app for saving thoughts and useful material before
sorting them. Its guiding idea is **Capture now. Sort later.**

## What it does

- Saves text, photos and image files as captures in an Inbox
- Labels a capture as a note, task, idea or reference, or leaves it unsorted
- Edits and deletes captures
- Sets a reminder on a capture, delivered as a notification on the phone
- Follows the system's light or dark appearance

Captures and photos are stored on the phone. There is no account or server.
Android is the first target. The reminder calendar is not available on iOS yet.

## Technology stack

- Expo SDK 57 and React Native 0.86
- Expo Router with file-based routes in `src/app`
- TypeScript with strict project conventions
- `expo-sqlite` for on-device storage
- `expo-notifications` for reminders
- Uniwind and Tailwind CSS 4
- `@expo-google-fonts/inter` for Inter 400/500/600
- Expo splash-screen and automatic system appearance support

## Setup

```bash
npm install
npx expo start
```

Use the existing Expo development server when one is already running; do not
start, stop, restart, or replace it as part of routine work.

## Android build

```bash
npx eas-cli@latest build --platform android --profile preview
```

This makes an installable APK. It needs access to the Expo project. Reminders
do not work in Expo Go, so test them with this build.

## Project documents

- [Engineering constitution](docs/engineering-constitution.md)
- [Product requirements](docs/product-requirements.md)
- [AI development log](docs/ai-development-log.md)
