# Notee

Notee (Notepad) is an offline-first note-taking app built with Expo and React Native. It helps you capture ideas, shopping lists, goals, routines and guidance in one place, with rich-text editing, checklists and images — all stored locally on your device.

## Features

- **Five note types** from the New tab:
  - **Interesting Idea** — free-form rich-text notes
  - **Buying Something** — shopping and purchase notes
  - **Goals** — goals with tasks and sub-tasks
  - **Guidance** — step-by-step routine guidance
  - **Routine Tasks** — recurring routine checklists
- **Rich-text editor** with formatting toolbar, links, images (camera or photo library), video embeds, tables, dividers and custom note background colours.
- **Checklists and sub-tasks** with progress tracking for goals and routines.
- **Organize and triage** from the home screen: pin notes, select multiple notes to pin, delete or mark as finished, and view finished notes separately.
- **Search** across note titles and content, with notes grouped by category.
- **Onboarding and profile** flow, plus Settings to see stored note count, replay onboarding or delete all notes.
- **Offline and private** — notes are stored locally with AsyncStorage; there is no account or backend server.

## Tech stack

- [Expo](https://expo.dev) SDK 57 / React Native 0.86 / React 19
- [Expo Router](https://docs.expo.dev/router/introduction/) file-based routing with typed routes and React Compiler enabled
- TypeScript (strict)
- [Bun](https://bun.sh) (v1.3+) for installs, scripts and lockfile
- AsyncStorage for local persistence, React Native Paper, `react-native-pell-rich-editor`, Inter fonts

## Getting started

### Prerequisites

- [Bun](https://bun.sh) v1.3+
- For native builds: Android Studio (Android SDK + JDK 17) and/or Xcode on macOS

### Install and run

```bash
bun install
bun start
```

Then choose a target from the Expo CLI, or run directly:

```bash
bun run android   # Expo run:android
bun run ios       # Expo run:ios
bun run web       # Expo web
```

Android and iOS native folders are generated and git-ignored; run `bunx expo prebuild --platform android` (or `--platform ios`) when you need them locally.

### Quality checks

```bash
bunx prettier --check .
bunx eslint . --max-warnings=0
bun run typecheck
```

`bun run lint` (Expo ESLint) is also available for editor-style feedback. CI uses the stricter `eslint --max-warnings=0` command above so warnings fail the build.

### Build release binaries locally

```bash
bunx expo prebuild --platform android
cd android
./gradlew assembleRelease bundleRelease
```

Outputs:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

## Project structure

```text
app/
  _layout.tsx            Root stack, fonts, onboarding/login checks
  (tabs)/                Bottom tabs: home, finished, new, search, settings
  idea.tsx               Idea note editor
  buy.tsx                Buying note editor
  routine.tsx            Routine note editor
  goals.tsx              Goals editor with tasks and sub-tasks
  guidance.tsx           Guidance editor
  query/[id].tsx         Note viewer/editor for all note types
  onboarding.tsx         First-run onboarding
  [auth]/                Username setup screens
components/              Shared UI (note cards, modal screen, selection bar, etc.)
context/globalContext.tsx App-wide context
lib/notes.ts             Note types, storage helpers, search and formatting
constants/               Theme and layout constants
hooks/                   Color scheme and theme hooks
assets/                  Images, fonts and icons
.github/workflows/ci-release.yml  CI and release pipeline
```

## CI and releases

The GitHub Actions workflow (`.github/workflows/ci-release.yml`) runs on every push to `main` and can be triggered manually from the Actions tab.

On each run it:

1. Installs dependencies with `bun install --frozen-lockfile`.
2. Runs Prettier check, ESLint with warnings as errors, and the TypeScript compile check (`tsc --noEmit`).
3. Derives the release tag from `expo.version` in `app.json` (for example `1.0.0` → `v1.0.0`). Manual runs can pass a custom tag input.
4. Prebuilds the Android project and builds the release APK and AAB with Gradle.
5. Publishes a GitHub Release with auto-generated notes and the artifacts:
   - `notee-<tag>-release.apk`
   - `notee-<tag>-release.aab`

If the tag already exists, the pipeline runs the checks and skips the build and release. To publish a new release, bump `expo.version` in `app.json` and push to `main`, or run the workflow manually with a new tag.

> **Note:** the generated Android project uses debug signing for release builds. Configure a proper release keystore before distributing publicly on the Play Store.
