# How to Handle Multimodal Gestures

HarmonyOS smart watch sample ("GestureMix") that drives one object in a round arena with three inputs: one-finger pan moves it, the digital crown zooms it (0.5 to 2.0), and wrist tilt from the accelerometer pushes it. Input is accumulated between frames and applied once per `displaySync` frame, with pan inertia, a polar clamp, a low-pass filter and a radial deadzone on the accelerometer, touch priority over tilt, and a settings panel (deadzone, alpha, sensitivity, inertia, simulated tilt) saved in preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible 6.0.1(21), target 6.1.1(24) (`build-profile.json5`) |
| Kits | ArkUI (`PanGesture`, `onDigitalCrown`, `Polyline`), ArkGraphics 2D (`displaySync`), Sensor Service Kit (`sensor` accelerometer, 20 ms interval), ArkData (`preferences`) |
| Permissions | `ohos.permission.ACCELEROMETER` |
| Tests | Local unit tests with `@ohos/hypium` in `entry/src/test/` (`Filters.test.ets`, `Gestures.test.ets`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Arena, source label, settings panel, chart, crown handler on the page root, lifecycle hooks |
| `entry/src/main/ets/input/GestureAccumulator.ets` | Collects pan deltas and crown degrees, applies them per frame, inertia and polar clamp |
| `entry/src/main/ets/input/AccelFilter.ets`, `Deadzone.ets` | Low-pass filter and radial deadzone |
| `entry/src/main/ets/input/InputArbiter.ets` | Active source (TOUCH, CROWN, TILT, IDLE); tilt blocked 300 ms after touch |
| `entry/src/main/ets/input/InputLifecycle.ets` | Starts/stops the accelerometer, or a 50 Hz simulation timer when no sensor exists |
| `entry/src/main/ets/input/InputSettings.ets` | Load and save settings in preferences `gesturemix` |
| `entry/src/main/ets/common/Constants.ets` | All tuning values (gains, ranges, friction, timings) |

## Input pipeline invariants

- `PanGesture` reports a total offset; only the new part of each event is added. Never apply input directly in event handlers, only in the frame callback.
- The deadzone output starts at 0 at its edge (length minus deadzone), so the object does not jump.
- Frames longer than `MAX_FRAME_MS` (50 ms) are clamped so a resumed app does not jump.
- `onPageHide` and `aboutToDisappear` stop the sensor and the frame callback and reset accumulator, filter and arbiter; keep that symmetric with `onPageShow`.
- Crown events reach the page root through a focused button; the shape-only arena `Stack` cannot take focus.
- The emulator has no real accelerometer (or reports gravity on y); use the Simulated tilt switch there. `uinput`/`uitest` cannot send crown events.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later with the API 21+ SDK; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Unit tests: `hvigorw --mode module -p module=entry@default -p product=default -p buildMode=test test`.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
