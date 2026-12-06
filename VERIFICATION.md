# Combat Core 0.19.3 verification

Binary source: `2db75ef21889a95cd56f4081287e8f00523e9067`. Two independent clean `git archive` builds
have the same source archive and matching APK, OTA BIN, USB ZIP and instructions.
Each passed 201 Android tests in 40 suites,
Android lint, all eight native suites, five DShot capture regressions, three ESC
schema comparisons, ESP-IDF image checks and AM32 callback stack checks.

| Artifact | Bytes | SHA-256 |
|---|---:|---|
| `LoR-CRx-Link-1.63.apk` | 14155691 | `C640792C1C3B45B6263111992628B032775FD4847E9F8BD2CEB066EEB0DBADA0` |
| `Combat-Core-0.19.3.bin` | 1236576 | `F3567C40E3F93F5072F99EE36C46E53F6086F34C7571574AD1ABBDBC28C62854` |
| `Combat-Core-0.19.3-USB-Install.zip` | 785287 | `57CAA68791635F5700CC4CD46783407D998382D51907B55E061B32709949D260` |
| `USB_INSTALL.md` | 5797 | `56B4BCC53D744B72C333FA09E526C6BE3E577B6313A4554B1A99AEB29DD9207A` |

CRx Link 1.63 / code 64 was installed over wireless ADB on Pixel 6, cold-launched
successfully, and its installed APK hash matched both builds. The offline screen
was inspected and shows Combat Core naming. No Core firmware was flashed.
Build records, reproducibility.json, pixel-installation.json and SHA256SUMS.txt
are attached to the release. Public asset hashes are checked after publication.

Compatibility begins at this milestone. Tests reject prior schemas/identity/protocol
and old profile/manifest formats while retaining current persistence/security,
control, output ownership and maintenance checks. See [baseline policy](FRESH_START.md).
Physical powered-system/radio/electrical, phone USB, interrupted-power rollback
and production signing qualification remain open engineering gates.
