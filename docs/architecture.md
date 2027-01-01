# Architecture & Design Rationale

## Principles

1. **Segment by trust, not by convenience.** Every device class gets its own VLAN so a compromise in one segment cannot freely reach another.
2. **The firewall is the policy enforcement point.** Inter-VLAN routing happens on the firewall (router-on-a-stick / trunk to core switch), so every cross-segment flow is inspected and logged. At 10–50 users, firewall throughput is not a bottleneck if sized for inspected traffic.
3. **Default deny, explicit allow.** If a flow is not in the policy matrix below, it does not exist.
4. **Identity first.** Where a control can check *who* (802.1X, MFA, per-user VPN) instead of just *where from* (IP address), it does.
5. **Operable by a small team.** No control that needs daily babysitting; automation and alerting over manual review.

## Topology

- **Edge:** Firewall/router with dual-WAN (primary ISP + secondary ISP or LTE). NAT, stateful inspection, IDS/IPS, DNS filtering, VPN termination.
- **Core/access:** One or more managed PoE switches. Trunk ports (802.1Q, all VLANs) to firewall and APs; access ports assigned per device class. PoE powers phones, APs, and cameras — one UPS then protects the whole network core.
- **Wireless:** APs broadcast SSIDs mapped 1:1 to VLANs (Staff→20, Guest→70, IoT→50).
- **Servers:** On VLAN 30, wired only. Backup target on VLAN 30 or a dedicated backup interface; immutable copy leaves the building.

See the Mermaid diagram in the [README](../README.md#architecture) and [diagrams/architecture.mmd](../diagrams/architecture.mmd).

## Traffic flows (examples)

| Flow | Path | Policy |
|---|---|---|
| Staff → Microsoft 365 | VLAN 20 → firewall → WAN | Allowed, inspected, DNS filtered |
| Staff → file server SMB (445) | VLAN 20 → firewall → VLAN 30 | Allowed to server IPs only |
| Staff → printer (9100/IPP) | VLAN 20 → firewall → VLAN 50 | Allowed; printer cannot initiate back |
| Guest → internet | VLAN 70 → firewall → WAN | Allowed, rate-limited, client isolation |
| Guest → anything internal | VLAN 70 → RFC1918 | **Denied and logged** |
| Camera → internet | VLAN 60 → WAN | **Denied** (firmware via admin-staged updates) |
| Admin → switch/AP management | Admin host (VLAN 10 or jump host) → VLAN 10 | Allowed with MFA/unique creds; staff VLAN denied |
| VoIP phone → hosted PBX | VLAN 40 → WAN (SIP/RTP to provider) | Allowed to provider ranges; QoS EF marking |
| Remote staff → file server | VPN pool → firewall → VLAN 30 | Allowed per role after MFA |

## Inter-VLAN firewall policy matrix

Legend: ✅ allow (documented ports only) · ❌ deny · 🌐 internet only

| From \ To | Mgmt 10 | Staff 20 | Servers 30 | Voice 40 | IoT 50 | Cameras 60 | Guest 70 | Internet |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **Management 10** | — | ❌ | ✅ admin | ✅ admin | ✅ admin | ✅ NVR view | ❌ | 🌐 updates only |
| **Staff 20** | ❌ | — | ✅ app ports | ❌ | ✅ print only | ❌ | ❌ | 🌐 |
| **Servers 30** | ❌ | ❌ | — | ❌ | ❌ | ❌ | ❌ | 🌐 updates only |
| **Voice 40** | ❌ | ❌ | ❌ | — | ❌ | ❌ | ❌ | 🌐 SIP provider only |
| **Printers/IoT 50** | ❌ | ❌ | ❌ | ❌ | — | ❌ | ❌ | ❌ |
| **Cameras 60** | ❌ | ❌ | ❌ | ❌ | ❌ | — | ❌ | ❌ |
| **Guest 70** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | — | 🌐 rate-limited |
| **VPN pool** | ❌ | ❌ | ✅ per role | ❌ | ❌ | ❌ | ❌ | per tunnel policy |

Stateful return traffic for allowed sessions is permitted automatically; the matrix governs session initiation.

## Key decisions & trade-offs

- **Firewall-routed VLANs vs. L3 switch:** Firewall routing gives inspection/logging on every cross-segment flow. An L3 switch is faster but bypasses the firewall unless ACLs are maintained in two places — not worth it at this scale.
- **802.1X vs. PSK:** WPA3-Enterprise with RADIUS (cloud RADIUS or on the identity server) gives per-user revocation. If the office has no RADIUS, a long WPA3-Personal passphrase + MAC inventory is the documented fallback, with rotation on staff departure.
- **Cameras fully isolated:** IP cameras are a top IoT compromise source. No internet, no inbound except NVR viewing from Management. Remote viewing goes through VPN, never port-forwarding.
- **No port forwards:** Nothing inbound from the internet. Remote access is VPN/ZTNA only; hosted services live in the cloud.
- **Single firewall/switch:** Accepted single points of failure at this budget; mitigated by config backups, UPS, and a documented rapid-replacement plan. HA pair is the first upgrade if uptime requirements grow.

## Growth path

- Second site: `10.20.0.0/16`, same VLAN scheme, site-to-site IPsec/WireGuard, summarized routes.
- More users: `/24` per VLAN supports ~250 devices/segment; widen Staff to `/23` before renumbering anything else.
- Heavier security: dedicated logging/SIEM VLAN, NAC (802.1X on wired ports), internal IDS sensor on a SPAN port.
