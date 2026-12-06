# Combat Core compatibility baseline

6 December 2026: **Combat Core 0.19.3 / CRx Link 1.63 (Android code 64)** is the
fresh milestone. Compatibility support begins here and applies to future releases.
Pre-milestone firmware, phone trust, configuration schemas and profile formats are
not supported or migrated. Historical releases and audit records are history only.

## Baseline contract

| Surface | Baseline |
|---|---|
| Product identity | `Combat Core` on BLE and USB |
| Hardware | REV0.1, classic ESP32, 4 MB flash |
| Android | Android 8.0+, package `com.lordofrobots.lorcrxlink` |
| BLE protocol | 6, sealed P-256 ECDH / AES-GCM enrollment, token HMAC sessions |
| Configuration | Exact schema 15, dual records with CRC and revision checks |
| OTA manifest | Format 2, source protocol 6+, versions 0.19.3+ |
| Firmware packages | `Combat-Core-<version>.bin` and `Combat-Core-<version>-USB-Install.zip` |
| Phone stores | `combat_core_trust`, `combat_core_setup_profiles`, encrypted owner token v1 |
| Core stores | `combatcore` configuration and `combat_auth` phone ownership |
| Reusable ESC profiles | Current semantic profile formats; no old raw-image conversion |

Old protocol-5 update-only sessions, plaintext owner-token import, prior product
identities, unsequenced pairing invitations, configuration-schema converters,
old raw AM32 profile import and old firmware asset aliases have been removed.
CRSF requires the current 16-channel packet; missing samples remain unknown.
ESC responses require matching request IDs; lockout uses the Core's live mask.

Supported controllers and ESC hardware families remain current features. Their
device-specific wire layouts and safe inspection of unsupported devices are not
pre-milestone Combat Core compatibility and are retained.

## First installation

Install CRx Link 1.63. On an existing pre-milestone board, use the **clean USB
installer**, which erases old settings and pairing. Reconfigure and pair the phone
and controller afresh. There is no app-assisted migration from older firmware.
The APK update uses fresh trust/setup stores and does not import earlier ones.
Follow [installation](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/INSTALLATION.md) and the bundled [USB guide](https://github.com/LordofRobots/CRx_Link_Releases/blob/main/USB_INSTALL.md).

## Support from this point forward

Treat this table as the first supported contract. Preserve baseline settings,
ownership and profile semantics when releasing compatible updates. If a future
format changes, add an explicit, bounded migration from supported milestones,
tests for both endpoints and documented compatibility limits. Unknown formats
must fail closed. Do not add converters for anything before this baseline.
Hardware revision, protocol ranges, artifact names and SHA-256 validation remain
explicit in every release manifest. First install is clean; subsequent compatible
OTA updates retain baseline configuration and ownership.
