# Domain Glossary

| Term | Meaning | Evidence |
|---|---|---|
| Room | A Twilio Video session that participants connect to; identified by `roomName` and `roomSid` | `index.d.ts`, `src/TwilioVideo.ios.js` |
| Participant | A user connected to a Twilio Video room; has `sid` (session ID) and `identity` | `index.d.ts` |
| Local Participant | The current device's user in the room | `RoomEventArgs.localParticipant` in `index.d.ts` |
| Remote Participant | Any other participant in the room | `onRoomParticipantDidConnect` event |
| SID | Session Identifier — Twilio-assigned unique ID for rooms, participants, and tracks | `roomSid`, `participantSid`, `videoTrackSid` in `index.d.ts` |
| Track | A media stream unit (video, audio, or data) belonging to a participant | `index.d.ts` Track interface |
| Video Track | A participant's video stream; identified by `trackSid` and `trackName` | `onParticipantAddedVideoTrack` event |
| Audio Track | A participant's audio stream | `onParticipantAddedAudioTrack` event |
| Data Track | A participant's data channel (non-media messages) | `onParticipantAddedDataTrack` event |
| TrackIdentifier | `{ participantSid, videoTrackSid }` — used to bind `TwilioVideoParticipantView` to a specific remote track | `index.d.ts` |
| Local Video View | `TwilioVideoLocalView` — renders the local camera feed | `src/TwilioVideoLocalView.*` |
| Participant View | `TwilioVideoParticipantView` — renders a remote participant's video track | `src/TwilioVideoParticipantView.*` |
| WebRTC | Web Real-Time Communication protocol underlying Twilio Video | Package name, README |
| TWVideoModule | Native module name exposed to JS (`NativeModules.TWVideoModule`) | `src/TwilioVideo.ios.js` |
| RCTTWVideoModule | Objective-C React Native module class (iOS) | `ios/RCTTWVideoModule.h` |
| RCTTW | Prefix for Twilio WebRTC React Native Objective-C classes | `ios/` filenames |
| CustomTwilioVideoView | Primary Android Java class wrapping the Twilio Video Android SDK | `android/src/main/java/com/twiliorn/library/` |
| TwilioPackage | Android `ReactPackage` that registers the native modules with React Native | `android/src/main/java/com/twiliorn/library/TwilioPackage.java` |
| Expo Config Plugin | An Expo build-time plugin that modifies native project files (permissions) | `app.plugin.js`, `plugin/` |
| scaleType | Video scaling mode: `"fit"` or `"fill"` for video views | `index.d.ts` |
| cameraType | Camera selection: `"front"` or `"back"` | `index.d.ts` |
| Dominant Speaker | The participant currently most actively speaking, detected by Twilio | `onDominantSpeakerDidChange` event |
| Network Quality | Numeric quality level (0–5) reported per participant by Twilio | `onNetworkQualityLevelsChanged` event |
| Access Token | Twilio-issued JWT granting room access — NEVER stored in this repo; generated server-side | README, Twilio docs |
