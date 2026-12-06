# Combat Core USB maintenance

Baseline: Combat Core 0.19.3 / CRx Link 1.63. Pre-milestone Cores need the clean
desktop USB installer and fresh pairing/configuration. No earlier firmware is
supported. REV0.1 receiver TX must be isolated from Core RXD0 during USB use.

Connect a data-capable USB OTG cable and grant Android USB permission. A verified
`product=Combat Core` identity with valid Core ID, hardware, firmware and protocol
opens maintenance. A bridge VID/PID alone never authorizes maintenance or reset.

The dialog provides current identity/address/uptime, fresh health checks,
retained diagnostic logs, factory reset and a compatible firmware catalog.
Catalog entries begin at 0.19.3 and require manifest format 2, matching hardware
and protocol, exact canonical asset names, hash/size verification and USB restart
support. Compatible baseline updates preserve settings and pairing.

All mutations require exact-Core identity and fresh safe maintenance state.
Factory reset requires explicit confirmation and erases configuration, ownership,
gamepad bonds and storage. Firmware upload writes the inactive application slot;
success requires the same Core, exact version and completed startup probation.
Cancellation and failure keep output inhibition and bounded cleanup in force.

The receiver worker yields UART0 to USB maintenance and control remains inhibited.
Physical phone-to-Core USB, electrical, rollback and production signing
qualification remain open; build/Pixel APK checks do not close those gates.
