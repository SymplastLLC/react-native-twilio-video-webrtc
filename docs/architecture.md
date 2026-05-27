# Architecture

## Purpose

A React Native library that bridges the Twilio Video WebRTC SDK for both iOS and Android. It exposes a JavaScript API for connecting to Twilio Video rooms, displaying local and remote participant video, and handling video/audio/data track events.

## Runtime / Application Model

This is a React Native native module library (not a standalone app). It is installed as a dependency in a host RN or Expo application. At runtime, JavaScript components delegate to platform-specific native code via the React Native bridge.

- **iOS:** Objective-C modules (`RCTTWVideoModule`) loaded via CocoaPods with the `TwilioVideo` pod.
- **Android:** Java modules (`CustomTwilioVideoView`, `TwilioPackage`) compiled as an Android library, depending on `com.twilio:video-android`.

## Main Components

| Component | Path | Responsibility |
|---|---|---|
| `TwilioVideo` (iOS) | `src/TwilioVideo.ios.js` | Connect to/disconnect from Twilio Video room; emit room and track events |
| `TwilioVideo` (Android) | `src/TwilioVideo.android.js` | Same as iOS, Android implementation |
| `TwilioVideoLocalView` (iOS) | `src/TwilioVideoLocalView.ios.js` | Render local camera preview |
| `TwilioVideoLocalView` (Android) | `src/TwilioVideoLocalView.android.js` | Render local camera preview |
| `TwilioVideoParticipantView` (iOS) | `src/TwilioVideoParticipantView.ios.js` | Render a remote participant's video track |
| `TwilioVideoParticipantView` (Android) | `src/TwilioVideoParticipantView.android.js` | Render a remote participant's video track |
| iOS Native Module | `ios/RCTTWVideoModule.m` | Core Objective-C bridge; manages room connection, tracks, and events |
| iOS Local View Manager | `ios/RCTTWLocalVideoViewManager.m` | Native view manager for local video preview |
| iOS Remote View Manager | `ios/RCTTWRemoteVideoViewManager.m` | Native view manager for remote video |
| Android Native View | `android/src/main/java/com/twiliorn/library/CustomTwilioVideoView.java` | Core Android video view |
| Android View Manager | `android/src/main/java/com/twiliorn/library/CustomTwilioVideoViewManager.java` | Exposes Android view to React Native |
| Android Remote Preview | `android/src/main/java/com/twiliorn/library/TwilioRemotePreview.java` | Remote participant video view |
| Android Package | `android/src/main/java/com/twiliorn/library/TwilioPackage.java` | RN package registration |
| Expo Config Plugin | `plugin/src/index.ts` | Injects camera/microphone permissions for Expo managed workflow |
| Type Declarations | `index.d.ts` | TypeScript interface for all public API |

## Data Flow

```
Host App (JS) 
  → TwilioVideo component 
    → NativeModules.TWVideoModule (connectToRoom, disconnect, publishAudio, publishVideo, etc.)
      → iOS: RCTTWVideoModule.m → TwilioVideo SDK → Twilio Video cloud
      → Android: CustomTwilioVideoView.java → Twilio Video Android SDK → Twilio Video cloud
  ← NativeEventEmitter events (onRoomDidConnect, onParticipantAddedVideoTrack, etc.)
    ← TwilioVideo component callbacks → Host App event handlers
```

Video rendering:
```
TwilioVideoLocalView / TwilioVideoParticipantView (JS)
  → Native View Manager (iOS: RCTTWLocalVideoViewManager / RCTTWRemoteVideoViewManager)
  → Native View Manager (Android: TwilioVideoPreviewManager / TwilioRemotePreviewManager)
    → Twilio SDK video renderer
```

## External Dependencies

| Dependency | Type | Evidence |
|---|---|---|
| Twilio Video iOS SDK (`TwilioVideo ~> 4.6`) | Native iOS SDK | `react-native-twilio-video-webrtc.podspec` |
| Twilio Video Android SDK (`com.twilio:video-android:7.6.1`) | Native Android SDK | `android/build.gradle` |
| React Native | Peer dependency (JS + native) | `package.json` |
| Expo (`>=47.0.0`) | Optional peer dependency | `package.json` peerDependenciesMeta |
| expo-build-properties | Optional peer dependency | `package.json` |
| prop-types | JS runtime dependency | `package.json` |

## Notes for Agents

- The JS components are thin wrappers; business logic lives entirely in native code.
- iOS and Android implementations are independently maintained — a feature added to one platform may not exist on the other.
- The `plugin/build/` folder is compiled output from `plugin/src/` — never edit it directly.
- The Expo Config Plugin modifies `AndroidManifest.xml` and iOS `Info.plist` at build time via `withAndroidTwilioVideoWebrtc` and `withIosTwilioVideoWebrtc`.
