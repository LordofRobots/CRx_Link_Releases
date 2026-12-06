# CRx Link / Combat Core releases

Official engineering binaries and installation instructions.

**Combat Core 0.19.3 / CRx Link 1.63 (Android code 64)** is the fresh baseline.
Compatibility support starts here and applies to future releases. Pre-milestone
firmware, settings, trust and raw profile migrations have been removed.

[Download v0.19.3](https://github.com/LordofRobots/CRx_Link_Releases/releases/tag/v0.19.3)
· [Release notes](RELEASE_0.19.3.md) · [Fresh-start policy](FRESH_START.md)
· [Installation](INSTALLATION.md) · [USB instructions](USB_INSTALL.md)
· [Verification](VERIFICATION.md)

REV0.1 classic ESP32 / 4 MB; Android 8.0+; BLE protocol 6 and schema 15.
Install the APK. Use the clean USB installer for a pre-milestone Core, then set up
and pair afresh. Future compatible updates from this baseline retain settings.
The canonical OTA/USB filenames use Combat-Core; no old-name alias is provided.

Current gamepad/CRSF control, 16-channel radio display/mapping, neutral qualification,
Disarm/Rearm, S1-S4 outputs, supported ESC configuration, telemetry, sessions,
BLE OTA and USB maintenance remain. The Core owns output safety and timing.

Release assets include the APK, OTA BIN, clean USB ZIP, guides, format-2 manifest,
checksums and two matching committed-source build records. Physical/electrical,
phone USB, interrupted-power rollback and production-signing qualification remain
open engineering gates. Historical releases do not extend the support contract.
