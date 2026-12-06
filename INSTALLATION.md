# Installing CRx Link 1.63 and Combat Core 0.19.3

Download files from the [official release](https://github.com/LordofRobots/CRx_Link_Releases/releases/tag/v0.19.3).
Use this release only with Combat Core REV0.1, classic ESP32, 4 MB flash, and
Android 8.0 or newer. Export a setup profile before updating.

## 1. Install the Android app

Download `LoR-CRx-Link-1.63.apk` onto the phone, open it and allow installation
from the downloading browser/file app if Android asks. Install it as an update
to retain existing app data. The app does not update its own APK. If Android
reports a signing conflict, stop and check that the installed app came from the
same official channel; uninstalling can erase saved app data.

Keep Bluetooth on and allow Nearby devices permissions. Enable Location only
where Android requires it for Bluetooth discovery. For an already owned Core,
tap Connect and select it. For a clean/new Core, short-press PAIR to open app
enrollment, then select that Core and complete the app pairing flow. A long PAIR
hold is for gamepad replacement, not app enrollment or ESP32 download mode.

## 2. Establish the fresh baseline

Pre-milestone boards require the clean USB install below. The app does not migrate
their firmware, settings or phone ownership. Reconfigure and pair afresh after
installing. Compatibility support begins with 0.19.3 / 1.63.

For subsequent compatible baseline releases, connect with the current app while
disarmed and choose the firmware offer. Keep power and Bluetooth stable through
same-Core reconnection and startup verification. Compatible OTA retains settings.

## 3. Blank boards or a complete USB installation

Use `Combat-Core-0.19.3-USB-Install.zip` and follow its included `USB_INSTALL.md`
([online copy](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/USB_INSTALL.md)). Verify the checksums and positively identify the
Core and COM port. The complete 4 MB `Combat-Core-USB-Clean.bin` is written at
**0x0**; the separate `Combat-Core-0.19.3.bin` is the OTA application and must not
be substituted for it. Clean installation erases all Core settings, app ownership,
gamepad bonds, storage and rollback images. Review/restore settings afterward.

For CRSF, the USB package also installs the quiet bootloader. A previously
installed logging bootloader remains in place after an application-only OTA.
No runtime serial console is available in this firmware; use app diagnostics.

## 4. Select and check the control input

**Gamepad:** choose Gamepad in Setup and Save to Core. Use the existing saved
controller or hold PAIR for three seconds to replace it. CRSF is inactive; the
receiver worker listens silently for a USB maintenance probe. Phone Bluetooth remains available.

**CRSF / ELRS:** connect receiver TX to Core RXD0/GPIO3, receiver RX to
TXD0/GPIO1, and appropriate receiver power/common ground. Configure the receiver
for CRSF, 420000 baud, uninverted, and use AETR channel order. Select CRSF in Setup
and Save to Core. Gamepad management pauses, retaining its saved relationship.

UART0 shares the programming pins. **Disconnect/isolate receiver TX while USB
flashing. Before reconnecting receiver TX, isolate the USB programmer TX from
RXD0** unless hardware already switches these drivers. Closing a serial monitor
alone does not provide electrical isolation. A download-mode/no-sync error often
means another transmitter is still driving RXD0.

CH1 is right X, CH2 right Y, CH3 left Y and CH4 left X. CH3 must be centered for
reversible drive neutral. CH6/CH7 are analog auxiliaries, low=off; CH8-CH13 are
switches. Core 0.19.3 also supports CH5 and CH14-CH16 as switch assignments;
check radio mixes before assigning arm, LQ or RSSI channels. CH5 does not gate
arming. The dashboard shows CH1-CH16, and Setup shows all supported assignments.
See [receiver setup](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/CRSF_RECEIVER.md).

A healthy selected source can arm automatically after 500 ms of neutral mapped
controls and zero enabled output demand, subject to the shared safety/readiness
gates. No CH5 arm switch is needed. CRSF loses authority after more than 100 ms
without valid RC packets or immediately on fresh uplink LQ=0. App Stop/Disarm is
an explicit override and survives Setup saves. On Core 0.19.3, app Rearm releases
the matching app-disarm latch and starts fresh neutral qualification. Radio-link
loss/reconnect retains its existing policy. Switching modes clears prior
authority/history and requires new qualification.

Open the safety card's information icon to see exact blocking channels/output
demands, RC packet age and link statistics. Resolve any ESC setup requirement by
reading Sync or deliberately saving a matching manual throttle mode. Keep actuator
power isolated until neutral, input loss, app Stop and both mode transitions have
been checked. Live radio/motor/electrical qualification remains pending for this
engineering release; see [release details](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/RELEASE_0.19.3.md).

## 5. Phone USB maintenance

Core 0.19.3 and app 1.63 add a hidden diagnostics and firmware-maintenance panel
after exact Core identification through a compatible USB OTG connection. A
pre-milestone Core needs the clean desktop USB installation. Isolate receiver
TX before connecting the phone USB bridge. The panel provides health, retained
logs, settings-preserving application updates and an explicitly confirmed factory
reset. Keep the app open through the same-Core reboot and startup verification.
Physical phone-to-Core USB qualification remains pending; see
[USB maintenance](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/USB_MAINTENANCE.md).
