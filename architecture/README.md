# Architecture | Segmented PAM access

JumpServer CE 5.2.1 on Ubuntu, integrated into the existing VMware/pfSense lab. The topology is the documented November 28–29 state, not a later network redesign.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Five pfSense interfaces; dedicated ADMIN and PAM_MGMT networks.
- JumpServer uses ens39 and routes through pfSense.
- Scoped firewall policies preserve existing SOC traffic.

## Network plan

| Zone | Gateway | Key host |
|---|---|---|
| ADMIN | 192.168.210.254 | Windows Host .1 |
| PAM_MGMT | 10.10.40.1 | JumpServer .10 |
| LAN | 10.10.10.254 | Wazuh .10, Linux .20, Windows .30 |
| OPT1 | 10.10.20.1 | Kali .40 |
| WAN | VMware NAT / DHCP | Internet |

## Evidence and analysis

![Lab topology](topology.png)

*Design diagram: documented November 28–29 topology, not a packet capture.*

### EV-004 — Interface assignment

![Interface assignment](evidence/ev-004-interfaces.png)

pfSense lists WAN, LAN, OPT1, ADMIN and PAM_MGMT; the PAM gateway is 10.10.40.1/24.

### EV-015 — PAM routing

![PAM routing](evidence/ev-015-routing.png)

ens39 is 10.10.40.10/24 with default and ADMIN route through 10.10.40.1; HTTP status 200 confirms the displayed Internet test.

### EV-006 — LAN policy ordering

![LAN policy ordering](evidence/ev-006-lan-policy.png)

Block LAN subnets to PAM_SERVER appears above default allow. This proves configured ordering, not every possible source path.

### P06_NET02 — PAM egress policy

![PAM egress policy](evidence/p06-net02-pam-egress.png)

Six rules permit scoped Windows RDP/SSH, Linux SSH, DNS, NTP and Internet updates from PAM_SERVER.

## Limitations

- Endpoint NAT and same-LAN paths remain; mandatory PAM anti-bypass was not tested.
- The temporary HTTPS exception used later for Login ACL has no post-rollback CAP. Wazuh remains separate; no PAM log ingestion is claimed.
