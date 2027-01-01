# Example Wireless Configuration (Template)

SSID-to-VLAN mapping for the framework. **Template — use your own SSIDs/passphrases; never commit real credentials.**

| Setting | Office-Staff | Office-Guest | Office-IoT (optional) |
|---|---|---|---|
| VLAN | 20 | 70 | 50 |
| Security | WPA3-Enterprise (802.1X) | WPA3/WPA2-Personal | WPA2/WPA3-Personal |
| Auth | RADIUS (cloud or on-prem IdP), per-user | Shared passphrase, rotate quarterly | Unique long passphrase |
| Client isolation | Off (staff may need peer services) | **On** | On |
| Internet | Yes, filtered | Yes, filtered + rate-limited | No (firewall-enforced) |
| Band | 5/6 GHz preferred, band steering | 2.4 + 5 GHz | 2.4 GHz (IoT compatibility) |
| PMF (802.11w) | Required if clients support | Optional | Optional |

## RADIUS / 802.1X notes (staff SSID)

- RADIUS server: cloud RADIUS tied to Microsoft 365 / Google identity, or on-prem NPS/FreeRADIUS on VLAN 30 (10.10.30.12).
- EAP method: EAP-TLS (certificates) preferred; PEAP/MSCHAPv2 acceptable with server-certificate validation enforced on clients.
- Firewall: allow AP management IPs (VLAN 10) → RADIUS :1812/:1813 only.
- Deprovisioning: disabling the identity account kills Wi-Fi access immediately — no passphrase rotation needed.

## Fallback if no RADIUS

- WPA3-Personal with a 20+ character passphrase, stored in the company password manager, rotated on any staff departure and at least annually.
- Maintain a MAC inventory of staff devices; unknown MACs investigated (inventory control, not a security boundary by itself).

## RF basics

- Site survey before final AP placement; target −67 dBm or better for voice-grade coverage.
- 5 GHz: 40 MHz channels, non-overlapping plan; 2.4 GHz: channels 1/6/11, 20 MHz only.
- Disable WPS, legacy low rates (802.11b), and SSID broadcast is *not* a security control — leave SSIDs visible.
- AP management interfaces on VLAN 10 only; firmware on the monthly patch cycle.
