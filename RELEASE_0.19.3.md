# Combat Core 0.19.3 / CRx Link 1.63

Fresh engineering milestone for REV0.1 classic ESP32 / 4 MB and Android 8.0+.
Android versionCode **64**, BLE protocol **6**, configuration schema **15**.

- Combat Core naming across the app, firmware identity, source and release packages.
- Removed pre-milestone schema converters, update-only migration, plaintext token
  import, old product/asset aliases, raw profile conversion and older CRSF UI paths.
- Fresh app/Core trust and configuration stores. Compatibility support starts here
  and will be maintained for future releases; see [the baseline policy](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/FRESH_START.md).
- Current gamepad/CRSF control, all 16 radio channels, neutral qualification,
  Disarm/Rearm, independent outputs, ESC configuration, telemetry, sessions,
  BLE OTA and USB maintenance remain available.

Install **LoR-CRx-Link-1.63.apk** on Android. Pre-milestone Cores require
**Combat-Core-0.19.3-USB-Install.zip** for a clean install, followed by fresh setup
and pairing. The complete USB image is written at **0x0** and erases all settings,
ownership, bonds and storage. **Combat-Core-0.19.3.bin** is the separate OTA
application for this baseline and future compatible updates. No old-name alias
or pre-milestone migration is provided.

[Installation guide](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/INSTALLATION.md) · [USB instructions](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/USB_INSTALL.md)

Two independent clean builds of source `2db75ef21889a95cd56f4081287e8f00523e9067` match APK, OTA BIN,
USB ZIP and bundled instructions. Each passed **201 Android tests in
40 suites**, Android lint, all eight native suites, DShot capture
regressions, schema comparisons, firmware image checks and callback-stack checks.
Build records, reproducibility evidence and SHA-256 checksums are attached.

CRx Link installation on the wireless Pixel 6 is verified separately from Core
firmware installation. No Core was flashed for this release. Physical radio/mode
switch, powered motor/electrical, phone USB, interrupted-power rollback and
production-signing qualification remain open. This is an engineering release.
