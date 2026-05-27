# Agent Guide

## Repository Summary

| Field | Value |
|---|---|
| Repository | react-native-twilio-video-webrtc |
| Type | react-native-app (native module / library) |
| Primary Stack | React Native, JavaScript, Objective-C (iOS), Java (Android) |
| Runtime | Node.js 20.x / 22.x; iOS 10.0+; Android minSdk 21 |
| Owner / Domain | Nexus team — Video/WebRTC communications |
| Main Application / Service | React Native library wrapping Twilio Video WebRTC SDK for iOS and Android |

## What This Repository Owns

- React Native bridge for Twilio Video WebRTC (iOS + Android native modules)
- JavaScript API surface: `TwilioVideo`, `TwilioVideoLocalView`, `TwilioVideoParticipantView`
- TypeScript type declarations (`index.d.ts`)
- Expo Config Plugin (`app.plugin.js`, `plugin/`) for camera/microphone permission injection
- Example app (`Example/`) demonstrating usage

## Main Technologies

- React Native (peer dependency, consumer provides version)
- Twilio Video iOS SDK (`TwilioVideo ~> 4.6` via CocoaPods)
- Twilio Video Android SDK (`com.twilio:video-android:7.6.1`)
- Expo Module Scripts (`expo-module-scripts ^3.0.7`) for build/test tooling
- Expo Config Plugins (`expo/config-plugins`) for managed workflow support
- Prettier for JS formatting
- Yarn (package manager)
- Gulp for doc generation

## Important Paths

| Path | Purpose |
|---|---|
| `index.js` | Library entry point — re-exports all public components |
| `index.d.ts` | TypeScript type declarations for all public API |
| `src/TwilioVideo.ios.js` | iOS React Native component (JS bridge layer) |
| `src/TwilioVideo.android.js` | Android React Native component (JS bridge layer) |
| `src/TwilioVideoLocalView.ios.js` | Local video preview component (iOS) |
| `src/TwilioVideoLocalView.android.js` | Local video preview component (Android) |
| `src/TwilioVideoParticipantView.ios.js` | Remote participant video view (iOS) |
| `src/TwilioVideoParticipantView.android.js` | Remote participant video view (Android) |
| `ios/` | Native Objective-C bridge code — HIGH RISK |
| `ios/RCTTWVideoModule.m` | Core iOS native module (~27KB) — HIGH RISK |
| `android/` | Native Java bridge code — HIGH RISK |
| `android/src/main/java/com/twiliorn/library/` | Android native module Java files — HIGH RISK |
| `app.plugin.js` | Expo Config Plugin entry point |
| `plugin/src/` | Expo Config Plugin TypeScript source |
| `plugin/build/` | Compiled plugin output (generated — do not edit) |
| `Example/` | Example bare RN app for manual testing |
| `react-native-twilio-video-webrtc.podspec` | iOS CocoaPods spec |
| `android/build.gradle` | Android build configuration |
| `.github/workflows/node.js.yml` | CI workflow |

## Build, Test, and Run

| Task | Command |
|---|---|
| Install dependencies | `yarn install` |
| Build (expo-module) | `yarn build` |
| Test | `yarn test` |
| Lint (check) | `yarn lint` |
| Lint (fix) | `yarn lint:fix` |
| CI (lint only) | `yarn ci` |
| Clean | `yarn clean` |
| Install Example deps | `cd Example && yarn install` |
| Run Example (Metro) | `cd Example && yarn start` |

## API / Contract Notes

- Public API is the three exported components: `TwilioVideo`, `TwilioVideoLocalView`, `TwilioVideoParticipantView`.
- Full TypeScript interface declared in `index.d.ts` — changes to native bridge callbacks must be reflected here.
- The `TwilioVideo` component communicates with native via `NativeModules.TWVideoModule` and `NativeEventEmitter`.
- Native events: `onRoomDidConnect`, `onRoomDidDisconnect`, `onRoomDidFailToConnect`, `onRoomParticipantDidConnect/Disconnect`, `onParticipantAdded/RemovedVideoTrack`, `onParticipantAdded/RemovedAudioTrack`, `onParticipantAdded/RemovedDataTrack`, `onVideoChanged`, `onAudioChanged`, `onCameraDidStart`, `onCameraDidStopRunning`, `onCameraWasInterrupted`, `onNetworkQualityLevelsChanged`, `onDominantSpeakerDidChange`.
- Do not change event names or callback signatures without updating both native layers and `index.d.ts`.

## Generated Code

| Path | Generator / Source | Safe to edit? |
|---|---|---|
| `plugin/build/` | TypeScript compiler from `plugin/src/` | No |

## CI/CD

- Workflow: `.github/workflows/node.js.yml` — `Node.js CI`
- Triggers: push and pull_request to `master`
- Matrix: Node.js 20.x, 22.x
- Jobs: install deps (`yarn install`), then `yarn run ci` (runs Prettier lint check)
- No deployment or publish pipeline visible in this repo.

## Infrastructure / Deployment

- Published to npm as `react-native-twilio-video-webrtc` (upstream: blackuy/react-native-twilio-video-webrtc).
- No Docker, Helm, Argo CD, Kargo, Doppler, or Kubernetes configuration present.
- Consumed as a dependency in the Symplast practice-app or patient-app RN projects.

## Agent Rules

- Read this file first.
- Prefer minimal, targeted changes.
- Do not edit generated code (`plugin/build/`) unless explicitly requested.
- Do not modify iOS native bridge (`ios/`) or Android native bridge (`android/`) without explicit approval — these are HIGH RISK areas requiring native SDK knowledge.
- Do not change public API contracts (`index.d.ts`, exported component props) without checking downstream consumers.
- Do not modify production deployment configuration without human approval.
- Run the documented build and test commands before proposing completion.
- If repository facts are missing, update the docs instead of guessing.
- Never include Twilio access tokens, room tokens, or credentials in any file.
- When you add, rename, or remove endpoints, services, consumers, configs, or dependencies — update AGENTS.md and the relevant docs/ file in the same PR.

## Do Not Touch Without Explicit Approval

- `ios/` — Objective-C native module code (Twilio Video iOS SDK bridging)
- `android/` — Java native module code (Twilio Video Android SDK bridging)
- `react-native-twilio-video-webrtc.podspec` — CocoaPods spec (changes affect all iOS consumers)
- `android/build.gradle` — Android library build config
- `index.d.ts` — Public TypeScript API surface
- `plugin/build/` — Generated Expo Config Plugin output

## Known Unknowns

- Which Symplast app(s) consume this package and at what version pinned.
- Whether Symplast has local patches beyond the upstream blackuy fork.
- No npm publish workflow is visible; unclear if publishing is manual or automated.
- Twilio Video SDK version pinning strategy (iOS: `~> 4.6`, Android: `7.6.1`) — may need updating for Twilio SDK changes.
- Minimum React Native version compatibility matrix not documented.
