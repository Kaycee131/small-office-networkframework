# IP Addressing Plan

Private address space: **10.10.0.0/16** (site 1). One `/24` per VLAN. Site 2, if added later, uses `10.20.0.0/16` with the same VLAN layout for clean route summarization.

## Per-VLAN scheme

Every VLAN follows the same host pattern:

| Host range | Use |
|---|---|
| `.1` | Gateway (firewall interface) |
| `.2 – .49` | Static infrastructure (switches, APs, servers, NVR) |
| `.50 – .199` | DHCP pool |
| `.200 – .254` | Reserved — future static, DHCP reservations, growth |

## VLAN addressing table

| VLAN | Name | Network | Gateway | DHCP pool | DNS handed to clients |
|---:|---|---|---|---|---|
| 10 | Management | 10.10.10.0/24 | 10.10.10.1 | None (static only) | Firewall resolver |
| 20 | Staff | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.50–199 | Filtering resolver |
| 30 | Servers | 10.10.30.0/24 | 10.10.30.1 | None (static only) | Firewall resolver |
| 40 | Voice | 10.10.40.0/24 | 10.10.40.1 | 10.10.40.50–199 | Provider/firewall |
| 50 | Printers / IoT | 10.10.50.0/24 | 10.10.50.1 | 10.10.50.50–199 (reservations) | Firewall resolver |
| 60 | Cameras | 10.10.60.0/24 | 10.10.60.1 | None (static/reserved) | None needed |
| 70 | Guest | 10.10.70.0/24 | 10.10.70.1 | 10.10.70.50–199, 4-hour lease | Filtering resolver |
| — | VPN pool | 10.10.80.0/24 | n/a (tunnel) | Assigned by VPN server | Internal resolver |

## Static assignments (example)

| IP | Device | VLAN |
|---|---|---:|
| 10.10.10.2 | Core switch management | 10 |
| 10.10.10.3–.10 | AP management interfaces | 10 |
| 10.10.10.20 | Admin jump host | 10 |
| 10.10.30.10 | File/app server | 30 |
| 10.10.30.11 | NAS / backup target | 30 |
| 10.10.30.12 | Identity / RADIUS server (if on-prem) | 30 |
| 10.10.50.10–.19 | Printers (DHCP reservations) | 50 |
| 10.10.60.10 | NVR | 60 |
| 10.10.60.11–.40 | Cameras (static) | 60 |

## DHCP & DNS rules

- DHCP served by the firewall (single source of truth) unless a domain controller requires it — if so, DHCP relay/helper addresses point each VLAN at the server.
- Reservations (MAC → IP) for printers, phones, cameras: stable addresses keep firewall rules and monitoring accurate.
- Clients receive only the approved filtering resolver. Firewall blocks outbound UDP/TCP 53 and 853 (DoT) from client VLANs to any other destination; DoH is handled by DNS-category policy + endpoint browser policy.
- Internal name resolution: `*.office.local` (or the company's internal domain) resolves server/printer names; split-DNS if the same domain is used publicly.
- NTP: firewall is the internal time source; clients sync to it so logs correlate.

## IPv6 note

If the ISP provides IPv6, do not let it bypass this design: either run the same segmentation with prefix delegation per VLAN and equivalent firewall policy, or disable IPv6 on client VLANs until policy parity is in place. A flat IPv6 network next to a segmented IPv4 one defeats the framework.
