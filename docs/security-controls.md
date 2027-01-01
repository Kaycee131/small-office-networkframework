# Security Controls

Controls for the small-office framework, mapped to **NIST Cybersecurity Framework 2.0** functions and **CIS Controls v8**. Sized for a 10–50 user office with one IT generalist or an MSP.

## Control checklist

### Govern (GV) — NIST CSF 2.0
- [ ] Named owner for IT/security decisions; acceptable-use and remote-work policies signed by staff
- [ ] Asset inventory maintained (devices, software, accounts) — CIS 1, 2
- [ ] Risk decisions documented (e.g., single firewall accepted, HA deferred)

### Identify (ID)
- [ ] Hardware/software inventory reviewed monthly — CIS 1, 2
- [ ] Quarterly vulnerability scan of internal VLANs and external perimeter — CIS 7
- [ ] Data inventory: where client/employee data lives (M365/Google, server, NAS) — CIS 3

### Protect (PR)
- [ ] Segmentation + default-deny inter-VLAN firewall policy ([policy matrix](architecture.md#inter-vlan-firewall-policy-matrix)) — CIS 3, 13
- [ ] MFA on firewall admin, VPN, email/cloud, backup console; unique admin accounts — CIS 5, 6
- [ ] WPA3-Enterprise/802.1X on staff Wi-Fi (or documented PSK fallback) — CIS 6, 13
- [ ] EDR/antivirus + disk encryption + auto-patching on all endpoints/servers — CIS 7, 10, 11
- [ ] DNS filtering (malware/phishing), direct-DNS bypass blocked — CIS 9, 13
- [ ] Email security: SPF/DKIM/DMARC enforced, anti-phishing filtering — CIS 9
- [ ] Hardening: default credentials changed, unused ports/services disabled, firmware current — CIS 4
- [ ] Backups 3-2-1 with immutable/offsite copy — CIS 11
- [ ] Security awareness training + phishing simulation at least annually — CIS 14

### Detect (DE)
- [ ] IDS/IPS on WAN + inter-VLAN paths, high-severity alerts routed to a monitored mailbox/SIEM — CIS 13
- [ ] Centralized logging: firewall, DNS, VPN, servers; 90-day retention minimum — CIS 8
- [ ] Alerts: admin logins, MFA fatigue/repeated prompts, VPN failures, backup failures, new device on Management/Cameras VLAN

### Respond (RS)
- [ ] One-page incident response plan: who to call (MSP, insurer, bank), how to isolate a VLAN/host, evidence preservation basics — CIS 17
- [ ] Pre-agreed authority to disconnect guest/IoT segments during an incident

### Recover (RC)
- [ ] Quarterly backup restore test (file + full server image) — CIS 11
- [ ] Firewall/switch/AP config backups after every change, stored off-device
- [ ] Documented rebuild order: firewall → switch → APs → servers → endpoints

## Hardening baselines

**Firewall**
- Admin interface reachable only from Management VLAN; MFA; session timeout; config auto-backup.
- Inbound: deny all (no port forwards). Outbound: default allow for Staff with category/DNS filtering; restricted egress for Servers/Voice; deny for IoT/Cameras.
- IDS/IPS signatures auto-updated; start in alert mode, move high-confidence rules to block after tuning.

**Switches / APs**
- Management on VLAN 10 only; SSH/HTTPS with unique credentials (RADIUS/TACACS+ if available); disable Telnet/HTTP.
- Unused ports shut down or parked in an isolated dead VLAN; port security / 802.1X on staff drops where feasible.
- DHCP snooping + dynamic ARP inspection if the switch supports it (rogue DHCP / ARP spoofing protection).

**Endpoints / servers**
- CIS-benchmark-aligned baseline where practical: firewall on, SMBv1 off, RDP only via VPN/jump host with MFA, local admin removed from daily accounts.
- Patch SLA: critical OS/browser patches ≤ 14 days; firewall/network firmware ≤ 30 days (faster for exploited CVEs).

**Identity**
- Joiner/mover/leaver checklist: accounts, VPN, Wi-Fi (802.1X cert/credential), and SaaS access removed same day on departure.
- Password manager for the business; no shared credentials anywhere.

## What this does not cover

Physical security (locks, camera placement), application-level security for custom software, and compliance regimes (HIPAA/PCI DSS/CMMC) — if the office falls under one, treat this framework as the network layer and add the regime's specific controls on top.
