# LoR CRx Link / Battle Core releases

Official engineering binaries and installation instructions. Source remains in the private source repository.

## Current release

**Battle Core 0.19.2 / CRx Link 1.62 (Android versionCode 63)**

Battle Core REV0.1, classic ESP32 / 4 MB flash; Android 8.0+; BLE protocol 6 and configuration schema 15.

[Download the release](https://github.com/LordofRobots/CRx_Link_Releases/releases/tag/v0.19.2) | [Installation guide](INSTALLATION.md) | [USB instructions](USB_INSTALL.md) | [All releases](https://github.com/LordofRobots/CRx_Link_Releases/releases)

## What's new

- All 16 CRSF channels are visible, with matching output assignments on capable firmware. Basic setup supports Arcade/Tank and four arcade channel pairs.
- App Disarm survives Setup saves. Rearm releases the matching app-disarm generation and requires fresh 500 ms neutral qualification and readiness.
- Hidden USB maintenance identifies the exact Core and provides health, retained logs, factory reset and verified inactive-slot application updates.
- Application services, control runtime, health policy and maintenance ownership are separated, with independent output and ESC handlers.
- Dormant gamepad idle settings no longer affect CRSF mapping or neutral checks.

## Install

Install `LoR-CRx-Link-1.62.apk` first, then connect with actuator power isolated and use Firmware on Robot for the disarmed OTA upgrade. Keep the app open through same-Core reboot and startup verification. OTA preserves supported settings and pairing. The app does not update its own APK.

Blank/recovery boards use `Battle-Core-0.19.2-USB-Install.zip`. Its complete image is written at **0x0** and erases configuration, ownership, gamepad bonds, storage and rollback images. `Battle-Core-0.19.2.bin` is the OTA application; the two images are not interchangeable. See the [step-by-step guide](INSTALLATION.md).

Older Cores need a one-time BLE update or desktop USB installation before phone USB maintenance is available. On REV0.1, isolate receiver TX from RXD0 while USB is connected; isolate USB programmer TX before reconnecting receiver TX for CRSF operation. UART0 has no runtime serial console. A complete USB install also installs the quiet bootloader; OTA replaces only the application.

## Compatibility and engineering limits

The manifest accepts REV0.1 source protocols 5-6 and advertises USB maintenance version 1. Protocol-5 migration is update-only; full protocol-6 access requires `pair=ecdh1`. Earlier protocol-6 engineering builds without it need USB updating. Schema 15 is unchanged; older firmware cannot preserve its settings on downgrade. Export a setup profile first.

Disarmed pins held LOW remove the control signal, not motor power. Physical radio/mode-switch, powered motor/electrical, phone USB maintenance, interrupted-power rollback and production-signing qualification remain open. Historical device observations are separate from clean release-build evidence.

Release assets include the APK, OTA BIN, clean USB ZIP, installation instructions, manifest, SHA-256 checksums, independent build records and reproducibility evidence.
