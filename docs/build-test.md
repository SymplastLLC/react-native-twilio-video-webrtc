# Build and Test

## Prerequisites

- Node.js 20.x or 22.x
- Yarn (`npm install -g yarn`)
- For iOS native development: macOS, Xcode, CocoaPods
- For Android native development: Android Studio, Java 8+
- For Expo Config Plugin development: TypeScript compiler (via `expo-module-scripts`)

## Commands

| Task | Command | Notes |
|---|---|---|
| Install dependencies | `yarn install` | Run from repo root |
| Build (expo-module) | `yarn build` | Compiles `plugin/src/` → `plugin/build/` |
| Test | `yarn test` | Runs via `expo-module test` |
| Lint (check) | `yarn lint` | Prettier check on `src/**/*.js` |
| Lint (fix) | `yarn lint:fix` | Prettier auto-format on `src/**/*.js` |
| CI lint check | `yarn ci` | Alias for `yarn lint`; used in CI |
| Clean | `yarn clean` | Cleans build output |
| Install Example deps | `cd Example && yarn install` | |
| Run Example (Metro) | `cd Example && yarn start` | Bare RN app; requires device/emulator |

## iOS (Consumer App)

| Task | Command | Notes |
|---|---|---|
| Install CocoaPods | `cd ios && pod install` | Run inside the host app's `ios/` directory |
| Build iOS | Via Xcode or `npx react-native run-ios` | In the host app, not this library |

## Android (Consumer App)

| Task | Command | Notes |
|---|---|---|
| Build Android | Via Android Studio or `npx react-native run-android` | In the host app, not this library |

## CI Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `Node.js CI` (`.github/workflows/node.js.yml`) | push/PR to `master` | Install deps + run `yarn ci` (Prettier lint) on Node 20.x and 22.x |

## Troubleshooting

- If `yarn build` fails, ensure `expo-module-scripts` is installed (`yarn install`).
- If iOS pod install fails, check that `TwilioVideo ~> 4.6` is compatible with your Xcode/iOS deployment target.
- If Android build fails with SDK version errors, ensure `compileSdkVersion` and `targetSdkVersion` (default 30) match your host app's config; override via root project properties.
- The `Example/` app targets React Native 0.59.9 — it is a legacy example and may not build with modern tooling without updates.
- `plugin/build/` is gitignored for the build directory — run `yarn build` to regenerate it if missing.
