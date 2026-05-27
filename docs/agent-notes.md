# Agent Notes

## Safe Change Areas

- `src/*.js` — JavaScript bridge components (JS-only logic, no native code changes)
- `index.d.ts` — TypeScript declarations (safe to extend; do not remove or rename existing types)
- `docs/` — Documentation files
- `AGENTS.md`, `CLAUDE.md` — Agent guidance files
- `plugin/src/` — Expo Config Plugin TypeScript source (low risk; affects only Expo managed workflow builds)
- `Example/` — Example app for manual testing; changes here do not affect the library

## High-Risk Areas

- `ios/` — Objective-C native module code bridging the Twilio Video iOS SDK. Changes require iOS/Objective-C and Twilio SDK knowledge. Wrong changes can break video for all iOS consumers.
- `android/` — Java native module code bridging the Twilio Video Android SDK. Changes require Android/Java and Twilio SDK knowledge. Wrong changes can break video for all Android consumers.
- `react-native-twilio-video-webrtc.podspec` — CocoaPods spec. Changes affect how all iOS consumers integrate the library.
- `android/build.gradle` — Android library build config. SDK version changes affect all Android consumers.
- `index.d.ts` — Removing or renaming types is a breaking change for all TypeScript consumers.
- `plugin/build/` — Generated file; regenerate via `yarn build` after changing `plugin/src/`.

## Generated or Derived Files

- `plugin/build/` — Compiled Expo Config Plugin output from `plugin/src/`. Regenerate with `yarn build`. Do not edit manually.

## Recommended First Files to Read

1. `AGENTS.md` — Start here for repository overview, commands, and rules.
2. `index.js` — Library entry point showing the three exported components.
3. `index.d.ts` — Full TypeScript API surface; understand all public props and events before making changes.
4. `src/TwilioVideo.ios.js` — Core JS component showing how native bridge calls are made and events are consumed.
5. `ios/RCTTWVideoModule.m` — Core iOS native module (if working on iOS-specific behavior).
6. `android/src/main/java/com/twiliorn/library/CustomTwilioVideoView.java` — Core Android native view (if working on Android-specific behavior).
7. `docs/architecture.md` — Component relationships and data flow.

## Known Unknowns

- Which Symplast consumer apps import this package and at what pinned version.
- Whether Symplast has applied any patches or customizations beyond the upstream `blackuy/react-native-twilio-video-webrtc` fork.
- Whether there is an npm publish pipeline (no workflow visible for this).
- Whether the `Example/` app (targeting RN 0.59.9) is actively maintained or just a legacy reference.
- Twilio Video SDK version update cadence — iOS pinned to `~> 4.6`, Android to `7.6.1`; unknown if these need bumping.
- No unit or integration tests are visible beyond the CI lint check (`yarn ci`); test coverage is unknown.
