# Integrations

## API Contracts

This library does not own or expose an HTTP API. It wraps the Twilio Video SDK (native) and exposes a React Native component API.

The public JavaScript/TypeScript contract is defined in `index.d.ts`. Consumer applications must not bypass this interface.

## External Services

| Service | Direction | Purpose | Evidence |
|---|---|---|---|
| Twilio Video Cloud | Outbound (runtime) | WebRTC media signaling and TURN/STUN relay for video calls | README, Twilio SDK dependencies |
| Twilio Video iOS SDK (`TwilioVideo ~> 4.6`) | Inbound (consumed) | Native iOS library providing WebRTC capabilities | `react-native-twilio-video-webrtc.podspec` |
| Twilio Video Android SDK (`com.twilio:video-android:7.6.1`) | Inbound (consumed) | Native Android library providing WebRTC capabilities | `android/build.gradle` |

## Shared Specs / Generated Clients

- No OpenAPI specs or generated HTTP clients.
- The Expo Config Plugin (`plugin/build/`) is generated from `plugin/src/` via `yarn build` (TypeScript compiler via `expo-module-scripts`).

## Infrastructure Integrations

- No Docker, Helm, Argo CD, Kargo, Terraform, or Kubernetes configuration.
- No Doppler secrets configuration.
- Published to npm as `react-native-twilio-video-webrtc` (upstream: `blackuy/react-native-twilio-video-webrtc`; Symplast fork at `SymplastLLC/react-native-twilio-video-webrtc`).

## Consumed By (Known)

- Unknown — which Symplast apps consume this package is not documented in this repo.
- Likely consumers based on domain: `practice-app`, `patient-app`, or other RN apps with video visit features.

## Authentication / Credentials Note

- Twilio Video requires an **Access Token** (JWT) to connect to a room. This token is **generated server-side** (e.g., by `SymplastLLC/twilio-api`) and passed to the `connectToRoom` method at runtime.
- No Twilio credentials are stored or referenced in this library repository.
