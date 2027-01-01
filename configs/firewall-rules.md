# Example Firewall Rule Set (Template)

Vendor-neutral rule summary implementing the [policy matrix](../docs/architecture.md#inter-vlan-firewall-policy-matrix).
Translate into pfSense/OPNsense, Fortinet, SonicWall, Meraki, etc. **Template only — adapt addresses/ports to your environment.**

## Objects

| Object | Value |
|---|---|
| NET_MGMT | 10.10.10.0/24 |
| NET_STAFF | 10.10.20.0/24 |
| NET_SERVERS | 10.10.30.0/24 |
| NET_VOICE | 10.10.40.0/24 |
| NET_IOT | 10.10.50.0/24 |
| NET_CAMERAS | 10.10.60.0/24 |
| NET_GUEST | 10.10.70.0/24 |
| NET_VPN | 10.10.80.0/24 |
| SRV_FILE | 10.10.30.10 |
| SRV_NAS | 10.10.30.11 |
| NVR | 10.10.60.10 |
| DNS_APPROVED | <filtering-resolver-IP> |
| SIP_PROVIDER | <hosted-PBX provider ranges> |

## Rules (in order, first match wins; stateful return traffic auto-allowed)

### Global
1. Block bogons / RFC1918 source on WAN; block inbound WAN entirely (no port forwards).
2. Allow clients → DNS_APPROVED :53; block all client VLANs → any :53/:853 (DNS bypass prevention).
3. Allow all VLANs → firewall NTP :123.

### Staff (VLAN 20)
4. Allow NET_STAFF → SRV_FILE :445 (SMB), :443 (app) — adjust to actual services.
5. Allow NET_STAFF → NET_IOT :9100, :631 (printing).
6. Allow NET_STAFF → Internet (HTTP/HTTPS + approved categories), IDS/IPS + DNS filtering applied.
7. Block NET_STAFF → NET_MGMT, NET_CAMERAS, NET_GUEST, NET_VOICE. Log.

### Servers (VLAN 30)
8. Allow NET_SERVERS → Internet :80/:443 to update endpoints only (or scheduled update window).
9. Block NET_SERVERS → all internal VLANs (servers never initiate to clients).

### Voice (VLAN 40)
10. Allow NET_VOICE → SIP_PROVIDER :5060/:5061 + RTP range per provider docs. QoS: mark EF, priority queue.
11. Block NET_VOICE → all internal + general internet.

### Printers / IoT (VLAN 50)
12. Block NET_IOT → Internet and all internal VLANs. (Print jobs are initiated from Staff; stateful replies pass.)

### Cameras (VLAN 60)
13. Allow admin jump host (10.10.10.20) → NVR :443 (viewing).
14. Block NET_CAMERAS → everything. Log attempts (compromise indicator).

### Guest (VLAN 70)
15. Allow NET_GUEST → Internet, rate limit e.g. 25 Mbps down / 10 up per client, client isolation on AP.
16. Block NET_GUEST → all RFC1918. Log.

### Management (VLAN 10)
17. Allow NET_MGMT → switch/AP/firewall management interfaces; allow jump host → servers admin ports (SSH/RDP) with MFA at the host.
18. Allow NET_MGMT → Internet update servers only.

### VPN
19. Allow NET_VPN → SRV_FILE :445/:443 per role group; block NET_VPN → NET_MGMT/NET_CAMERAS/NET_GUEST.

### Default
20. Block + log everything else, all interfaces.

## Notes
- Enable IDS/IPS on WAN, Staff, Guest, and inter-VLAN paths; alert first, block high-confidence signatures after tuning.
- Geo-block inbound (nothing inbound anyway) and consider egress geo/category policy per business need.
- Back up config after every change; store off-device with the 3-2-1 backups.
