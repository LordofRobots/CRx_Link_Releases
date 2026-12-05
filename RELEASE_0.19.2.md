# Battle Core 0.19.2 / CRx Link 1.62

Engineering release for Battle Core REV0.1, classic ESP32 with 4 MB flash.
Android versionCode 63; BLE protocol 6 and configuration schema 15 are unchanged.
Install the companion app first, then update the Core using the
[installation guide](INSTALLATION.md).

- All 16 CRSF channels are visible, with matching output assignments on capable
  firmware. Basic setup exposes Arcade/Tank and the four arcade channel pairs.
- App Disarm survives Setup saves; Rearm releases only the matching app-disarm
  generation and requires fresh 500 ms neutral qualification and readiness.
- Hidden USB maintenance identifies the exact Core and provides health, retained
  logs, factory reset and verified inactive-slot application updates. REV0.1
  receiver TX requires physical isolation from the USB transmitter.
- Application services, control runtime, health policy and maintenance ownership
  are separated. Per-port PWM/DShot handlers and ESC configuration handlers retain
  independent ownership and safety checks.
- Dormant gamepad idle settings no longer affect CRSF mapping or neutral checks.

`LoR-CRx-Link-1.62.apk` updates the Android app. `Battle-Core-0.19.2.bin` is the OTA
application image; `Battle-Core-0.19.2-USB-Install.zip` is a complete clean install
that erases settings and pairing. The manifest advertises USB maintenance version 1.
OTA preserves supported settings; protocol-5 migration remains update-only.

Clean committed-source build records, checksums and reproducibility evidence
accompany the release. Historical device checks are separate from those builds.
Physical radio/mode-switch, powered motor/electrical, phone USB maintenance,
interrupted-power rollback and production-signing qualification remain open.
