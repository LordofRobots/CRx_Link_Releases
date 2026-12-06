# Combat Core CRSF / ELRS receiver setup

Baseline: Combat Core 0.19.3 / CRx Link 1.63. Compatibility support begins here;
pre-milestone Cores require clean USB installation and fresh setup/pairing.

Use a CRSF receiver at 420000 baud, uninverted, with AETR channel order. Connect
receiver TX to Core RXD0/GPIO3, receiver RX to TXD0/GPIO1, common ground and a
suitable receiver supply. REV0.1 UART0 is shared with USB programming: isolate
receiver TX from Core RXD0 during USB use so the receiver and USB bridge cannot
drive the same input together. Runtime serial console logging is disabled.

Select CRSF in Setup and Save to Core while disarmed. Gamepad control pauses;
its saved pairing is retained for later source selection. A decoded fresh radio
link qualifies automatically after 500 ms at neutral. CH5 is not reserved as an
arm switch. Any selected control/source/configuration change requires fresh
qualification. App Disarm remains latched across Setup saves; Rearm releases only
the matching latch and starts a fresh neutral/readiness check.

The Core inhibits outputs after more than 100 ms without valid RC packets or on
fresh uplink LQ=0. Old link statistics cannot authorize controls. Telemetry and
phone graphs are observers and cannot extend motor authorization.

All 16 radio channels are visible and assignable. Missing/stale packed channel
data remains unknown. Basic Arcade offers CH3/CH4, CH2/CH1, CH3/CH1 and CH2/CH4
forward/turn pairs; Tank uses CH3 left and CH2 right. Reversible drive neutral is
mid-travel, including CH3. Expert/custom output assignments expose all channels.

| Stable input code | Radio channel |
|---|---:|
| RX, RY, LY, LX | CH1, CH2, CH3, CH4 |
| L2B, LT, RT | CH5, CH6, CH7 |
| FACE_R, FACE_T, L1, R1 | CH8, CH9, CH10, CH11 |
| FACE_L, FACE_B, R2B, SELECT, START | CH12, CH13, CH14, CH15, CH16 |

Confirm the transmitter assignments before mapping outputs: some receiver setups
place link statistics on CH5 or CH14-CH16. The safety information card reports
live blocking channels, mapped output demands, packet age and link statistics.
Resolve pending ESC Sync or explicitly select a matching manual throttle mode.
Physical radio/mode-switch and powered actuator qualification remains open;
build tests and phone APK installation are separate evidence.
