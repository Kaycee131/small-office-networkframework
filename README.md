# Small Office Network Framework

A security-first network design framework for a small office (10–50 users, single site, hybrid cloud). It provides a complete, vendor-neutral blueprint — segmentation, IP addressing, wireless, firewall policy, remote access, and security controls mapped to NIST CSF 2.0 and CIS Controls v8 — that a small business can implement with commodity hardware or hand to an MSP.

**Author:** Kelechi Chukwu — Cybersecurity & IT Security Analyst | Incident Response | Threat Monitoring | Risk Assessment | M.S. Computer Science (Cybersecurity concentration)

![Small office network architecture diagram](diagrams/architecture.svg)

---

## Why this design

Most small offices run a flat network: one router, one subnet, everything can talk to everything. That means a compromised guest phone, printer, or IoT device can reach file servers, cameras, and admin interfaces. This framework fixes that with the same principles used in enterprise networks — segmentation, least-privilege firewall policy, identity-based access, and centralized logging — scaled down to hardware and effort a small office can actually afford and maintain.

## Design goals

1. **Segment by trust level** — staff, servers, voice, printers/IoT, guests, and cameras never share a broadcast domain.
2. **Least-privilege inter-VLAN policy** — default deny between segments; only documented flows are allowed.
3. **Identity over shared passwords** — WPA3-Enterprise / 802.1X where feasible, MFA on all admin and remote access.
4. **Visibility** — firewall, DNS, and endpoint logs shipped to one place; alerts on the events that matter.
5. **Resilience** — dual-WAN failover option, 3-2-1 backups, documented recovery.
6. **Vendor-neutral** — any business-class firewall, managed switches, and APs can implement it; example configs are templates, not lock-in.

## Assumptions

| Item | Assumption |
|---|---|
| Users | 10–50 staff, single physical site |
| Workloads | Microsoft 365 / Google Workspace, a small on-prem file/app server or NAS, cloud apps |
| Voice | Cloud VoIP (hosted PBX) with desk phones and/or softphones |
| Devices | Laptops/desktops, printers, IP cameras + NVR, smart TVs / IoT |
| Remote work | Hybrid — some staff connect from home |
| Budget posture | Business-class hardware, no enterprise licensing required |
| Admin model | One IT generalist or MSP; design must be operable by a small team |

## Architecture

```mermaid
flowchart TB
    Internet((Internet))
    ISP1[Primary ISP]
    ISP2[Secondary ISP / LTE failover]
    FW[Firewall / Router<br/>IDS-IPS · DNS filtering · VPN]
    SW[Managed Core / Access Switches<br/>802.1Q VLAN trunks · PoE]
    AP[Wireless APs<br/>WPA3-Enterprise]
    Internet --> ISP1 --> FW
    Internet --> ISP2 --> FW
    FW --> SW
    SW --> AP
    SW --> Staff[VLAN 20 · Staff]
    SW --> Servers[VLAN 30 · Servers / NAS]
    SW --> Voice[VLAN 40 · VoIP]
    SW --> IoT[VLAN 50 · Printers / IoT]
    SW --> Cameras[VLAN 60 · Cameras / NVR]
    AP --> StaffWiFi[SSID: Office-Staff]
    AP --> Guest[VLAN 70 · Guest Wi-Fi<br/>client isolation]
    Remote[Remote staff] -->|WireGuard / IPsec VPN + MFA| FW
    FW --> Logs[Logging / SIEM<br/>syslog + alerts]
```

Traffic between VLANs is routed and inspected by the firewall. Nothing crosses segments unless the [firewall policy matrix](docs/architecture.md#inter-vlan-firewall-policy-matrix) explicitly allows it.

## Network segmentation

| VLAN | Name | Subnet | Gateway | Purpose | Access policy |
|---:|---|---|---|---|---|
| 10 | Management | 10.10.10.0/24 | 10.10.10.1 | Switch/AP/firewall management, admin jump host | Admin workstations only; no internet except update servers |
| 20 | Staff | 10.10.20.0/24 | 10.10.20.1 | Staff laptops/desktops (wired + staff SSID) | Internet, servers (approved ports), printers; no management, no cameras |
| 30 | Servers | 10.10.30.0/24 | 10.10.30.1 | File/app server, NAS, domain/identity, backup target | Inbound only from Staff on documented ports; outbound updates only |
| 40 | Voice | 10.10.40.0/24 | 10.10.40.1 | VoIP desk phones | Hosted PBX / SIP provider only; QoS prioritized |
| 50 | Printers / IoT | 10.10.50.0/24 | 10.10.50.1 | Printers, smart TVs, IoT | No internet by default; staff may initiate print jobs only |
| 60 | Cameras | 10.10.60.0/24 | 10.10.60.1 | IP cameras + NVR | Fully isolated; NVR viewing only from Management/admin |
| 70 | Guest | 10.10.70.0/24 | 10.10.70.1 | Guest Wi-Fi | Internet only, client isolation, rate-limited, captive portal optional |

Full addressing (DHCP scopes, static ranges, reservations): [docs/ip-addressing.md](docs/ip-addressing.md)

## IP addressing plan (summary)

- Private range: `10.10.0.0/16`, one `/24` per VLAN (254 hosts each — ample for 10–50 users, room to grow).
- `.1` gateway (firewall), `.2–.49` static infrastructure, `.50–.199` DHCP pool, `.200–.254` reserved for future/static assignments.
- DHCP reservations for printers, phones, cameras, and servers so firewall rules and documentation stay stable.
- Internal DNS on the firewall or server; DNS filtering enforced by redirecting/blocking outbound port 53/853 except from the approved resolver.

## Hardware bill of materials (vendor-neutral)

| Role | Minimum spec | Example tier |
|---|---|---|
| Firewall/router | Stateful firewall, VLANs, IDS/IPS, VPN, dual-WAN, gigabit+ throughput with inspection on | pfSense/OPNsense appliance, or business UTM (Fortinet / SonicWall / Meraki class) |
| Core/access switch | Managed L2/L3, 802.1Q, PoE+ for phones/APs/cameras, 802.1X capable | 24/48-port managed PoE switch |
| Wireless APs | Wi-Fi 6/6E, multi-SSID with VLAN mapping, WPA3-Enterprise, PoE | 1 AP per ~1,500–2,500 sq ft, site survey recommended |
| UPS | Sized for firewall + switch + NVR runtime ≥ 15 min | Line-interactive UPS with network shutdown signaling |
| Cabling | Cat6/Cat6A structured runs, labeled patch panel | — |
| Backup | NAS or server + immutable cloud copy | 3-2-1 (see Security controls) |

No prices are quoted — costs vary by region and vendor; size the firewall for inspected throughput, not headline routing speed.

## Wireless design

| SSID | VLAN | Security | Notes |
|---|---:|---|---|
| `Office-Staff` | 20 | WPA3-Enterprise (802.1X, RADIUS) preferred; WPA3-Personal with long passphrase as fallback | Per-user credentials, disable on departure |
| `Office-Guest` | 70 | WPA3/WPA2-Personal, rotated quarterly | Client isolation, internet-only, bandwidth cap |
| `Office-IoT` (optional) | 50 | WPA2/WPA3-Personal, unique passphrase | Only for devices that cannot do 802.1X |

- Disable WPS and legacy 802.11b rates; enable PMF (802.11w) where clients support it.
- Band steering / 5 GHz preference; channel plan from a quick site survey to avoid co-channel interference.

## Security controls

Mapped in detail in [docs/security-controls.md](docs/security-controls.md). Highlights:

- **Firewall:** default-deny inter-VLAN and inbound; egress filtering; geo/IP blocklists where appropriate.
- **IDS/IPS:** enabled on WAN and inter-VLAN paths, tuned to alert (then block) on high-confidence signatures.
- **DNS security:** filtering resolver (malware/phishing categories), block direct-to-internet DNS from clients.
- **Identity & MFA:** MFA enforced on firewall admin, VPN, Microsoft 365/Google, and backup consoles; unique admin accounts, no shared admin password.
- **Endpoint:** EDR/antivirus on every workstation and server, disk encryption, automatic OS/app patching.
- **Backups:** 3-2-1 — 3 copies, 2 media, 1 offsite/immutable; quarterly restore test.
- **Logging:** firewall, DNS, VPN, and server logs to a central syslog/SIEM (even a lightweight one); alert on admin logins, VPN failures, IDS high-severity, and backup failures.
- **Hardening:** disable unused switch ports or park them in a dead VLAN, change all default credentials, firmware update schedule, config backups after every change.

Controls are mapped to **NIST Cybersecurity Framework 2.0** (Govern, Identify, Protect, Detect, Respond, Recover) and **CIS Controls v8** in the security-controls doc.

## Remote access

- **VPN:** WireGuard or IPsec (IKEv2) with MFA; remote users land in a dedicated VPN pool with access only to the resources their role needs — never flat access to the whole LAN.
- **ZTNA option:** for cloud-first offices, a ZTNA agent (per-app access, device posture checks) can replace or complement VPN.
- Split tunneling decided by policy: full tunnel for inspection on managed devices; document the choice and why.

## Redundancy & failover

- Dual-WAN with automatic failover (second ISP or LTE/5G backup) for internet and VoIP continuity.
- UPS for network core; config backups stored off-device.
- Single firewall/switch is an accepted risk at this scale — mitigate with cold-spare or rapid-replacement plan and documented restore steps.

## Implementation roadmap

| Phase | Work | Outcome |
|---|---|---|
| 1. Assess | Inventory devices/users, site survey, confirm ISPs and cabling | Signed-off scope and addressing plan |
| 2. Core build | Firewall, switches, VLANs, DHCP/DNS, firewall policy | Segmented network live, policy matrix enforced |
| 3. Wireless & voice | APs, SSIDs, 802.1X/RADIUS, VoIP VLAN + QoS | Staff/guest/IoT wireless, phones working |
| 4. Security layer | IDS/IPS tuning, DNS filtering, MFA, EDR, backups, logging/alerts | Controls in docs/security-controls.md checked off |
| 5. Remote access | VPN/ZTNA with MFA, per-role access | Hybrid staff connected securely |
| 6. Validate & document | Test checklist below, as-built docs, admin handover | Sign-off; maintenance calendar starts |

## Testing / validation checklist

- [ ] Guest client cannot reach any RFC1918 address except its gateway/DNS
- [ ] Staff client can reach servers/printers on approved ports only; management VLAN unreachable
- [ ] Camera VLAN has no internet and no inbound access except NVR viewing from admin
- [ ] VoIP calls clear under load (QoS working); failover to secondary WAN tested
- [ ] VPN requires MFA; VPN user reaches only role-approved resources
- [ ] DNS filtering blocks a known test domain; direct DNS bypass blocked
- [ ] IDS alert fires on a safe test signature and reaches the alert mailbox/SIEM
- [ ] Backup restore of a sample file/server succeeds; config restore tested
- [ ] Port scan from guest and staff VLANs matches the policy matrix

## Maintenance & monitoring

- Weekly: review alerts, backup status, failed logins.
- Monthly: patch review (firewall, switches, APs, servers), log review, account audit (leavers disabled).
- Quarterly: restore test, firewall rule review, guest passphrase rotation, vulnerability scan.
- Annually: design review against headcount/growth; hardware lifecycle check.

## Future scaling

- Add a second site with site-to-site VPN and summarized routes (`10.20.0.0/16` for site 2).
- Move identity fully to cloud IdP with conditional access; expand 802.1X to wired ports.
- Dedicated security VLAN/SIEM appliance as log volume grows; NAC for device onboarding.
- SD-WAN if multiple sites or cloud latency becomes a driver.

## Repository structure

```
.
├── README.md                  # This overview
├── docs/
│   ├── architecture.md        # Design rationale, traffic flows, firewall policy matrix
│   ├── ip-addressing.md       # Full addressing, DHCP scopes, reservations
│   └── security-controls.md   # NIST CSF 2.0 / CIS Controls v8 mapping, hardening
├── configs/
│   ├── firewall-rules.md      # Example firewall rule set (template)
│   ├── switch-vlan-config.txt # Example managed-switch VLAN config (template)
│   └── wireless-config.md     # Example SSID / RADIUS configuration summary
└── diagrams/
    ├── architecture.svg       # Architecture diagram (embedded above)
    └── architecture.mmd       # Mermaid source for the architecture diagram
```

> Example configs are templates with placeholder values — adapt to your hardware and change every credential before use.

## License

MIT — use and adapt freely; attribution appreciated.
