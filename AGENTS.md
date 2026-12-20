# How To Use Magnetometer

HarmonyOS smart watch codelab for the magnetic field sensor. The main page subscribes to `sensor.SensorId.MAGNETIC_FIELD` every 100 ms, shows the field magnitude in microtesla and classifies it (too weak below 25, normal up to 65, interference above 65, strong interference above 120) with a matching color. A **Calibrate** button opens a calibration page that samples at 50 ms while the user moves the watch in a figure 8, waits until each axis range exceeds 60, computes hard-iron offsets ((max + min) / 2) and saves them to preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 5.1.1(19), target and compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor`), preferences through `@ohos.data.preferences` |
| Permissions | None (the magnetometer needs no permission) |
| Bundle name | `com.hmosdemos.wearable.how_to_use_magnetometer` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Live magnitude, status text and color, `startSensor`/`stopSensor` guards, navigation to calibration |
| `entry/src/main/ets/pages/Calibrate.ets` | Min/max collection per axis, coverage check, offsets saved to preferences store `magcal` (`offsetX`, `offsetY`, `offsetZ`) |
| `entry/src/main/resources/base/element/string.json`, `color.json` | All UI text and status colors |

## Sensor lifecycle

- Only one `MAGNETIC_FIELD` subscription may be active: `Index` stops its own before pushing `Calibrate`, and restarts it in `onPageShow` and `onNavBarStateChange(true)`. The `listening` flag prevents a double `sensor.on`.
- `Calibrate` calls `sensor.off` in `finishCalibration` and in `aboutToDisappear`.
- The saved offsets are not read back anywhere; the main page shows the raw magnitude.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch for real readings; if `sensor.on` throws, the page shows the `error_sensor_unavailable` string. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Always pair `sensor.on` with `sensor.off`; new pages must stop the sensor when they disappear.
- Keep UI text in `string.json` (the pages use `$r('app.string.*')`).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
