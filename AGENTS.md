# Moveo

Workout companion for SportWatch, the watch half of Moveo. The user picks an exercise, sees a 3-second countdown and then swipes through workout pages with a running duration, distance, heart rate and calories. The health values do not come from the watch sensors: the phone app sends them as a text file through Wear Engine. The phone half is [moveo-mobile](https://github.com/Explore-In-HMOS/moveo-mobile). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: faMode`). No ArkTS, no `module.json5` |
| SDK | `compatibleSdkVersion` 4.0.0(10), `targetSdkVersion` 5.1.0(18) |
| System modules | `@system.file`, `@system.app`, `@ohos.router`; `@system.wearengine` through the vendored SDK. `@system.sensor` is imported but not used |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION` (declared; the code reads no sensor) |
| Supported devices | GT 4/5/6, GT 4/5 Pro, Fit 3/4, D2, Ultimate (README device list) |

## Layout

Paths are under `entry/src/main/js/MainAbility/` unless they start with `entry/`.

| Path | Role |
|---|---|
| `pages/index/` | The only page: exercise list, info page, countdown and the workout swiper, switched by flags in `data` |
| `common/constants.js` | Peer package name and fingerprint of the phone app |
| `common/` | Images |
| `utils/time.js` | Clock text |
| `wearengine/wearengine.js` | Vendored Huawei Wear Engine SDK, do not edit |

## Before it runs

| Value | File | Set to |
|---|---|---|
| `PHONE_APP_FINGERPRINT` (placeholder) | `common/constants.js` | Signing fingerprint of the phone app |
| `PHONE_APP_PACKAGE_NAME` | `common/constants.js` | Package name of the phone app. The committed value is another sample's; `moveo-mobile` uses `com.hmosdemos.moveo` |

- The phone app needs this app's bundle name, `com.hmosdemos.lite_wearable.moveo`, and its signing fingerprint.
- The watch must be paired in the Huawei Health app, and the phone app must be approved for Wear Engine: [Applying for the Wear Engine Service](https://developer.huawei.com/consumer/en/doc/connectivity-Guides/applying-wearengine-0000001050777982).

## How the watch and phone talk

- `onInit` sets the peer and calls `registerReceiver`. Text messages are only logged; for files, `data.name` is read with `file.readText`.
- The file has one `Key: value` pair per line. Known keys: `Steps`, `Calories`, `Distance` (meters, shown as km), `HeartRate`. Keep the key names in step with `HomeViewModel.kt` in `moveo-mobile`.
- Duration is the only value counted on the watch. Average speed, heart rate percentage and average heart rate are fixed text in `index.hml`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. For a physical watch, configure signing in DevEco Studio and do not commit the result.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Wear Engine needs a physical SportWatch paired with a phone; the exercise screens also work without a phone. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Keep the fingerprint placeholder; never commit real fingerprints.
- Lite JS only: `@system.*` modules and `@ohos.router`; no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
