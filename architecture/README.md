# Architecture | Segmented PAM access

JumpServer CE 5.2.1 runs on Ubuntu in its own management zone. pfSense connects eight interfaces and decides which zone may reach the PAM server and the managed assets.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Eight pfSense interfaces are up, with separate zones for administration, PAM, servers, users and security testing.
- Only the ADMIN zone can reach the PAM server; the PAM server can reach each asset only on its management ports.
- The Wazuh Manager sits outside the lab and receives logs through a WireGuard tunnel.

## Network plan

| Zone / interface | pfSense address | Key host | Role |
|---|---|---|---|
| WAN / em0 | 192.168.109.153/24 | VMware NAT | Internet access |
| LAN / em1 | 10.10.10.254/24 | Internal network | Not allowed to reach PAM |
| SEC_TEST / em2 | 10.10.20.1/24 | Kali 10.10.20.40 | Security testing |
| ADMIN / em3 | 192.168.210.254/24 | Admin PC 192.168.210.1 | Only zone allowed to reach PAM |
| PAM_MGMT / em4 | 10.10.40.1/24 | JumpServer 10.10.40.10 | PAM gateway |
| APP_SERVER / em5 | 10.10.30.1/24 | Linux-APP-01 10.10.30.20 | Linux asset |
| USER / em6 | 10.10.50.1/24 | Windows-ENDPOINT-01 10.10.50.30 | Windows asset |
| WG_OCI / tun_wg0 | 10.99.0.2/24 | Wazuh Manager 10.99.0.1 | SIEM over WireGuard |

The full rule set is in the [firewall policy](../config/firewall-policy.md).

## Evidence and analysis

![Lab topology](topology.png)

*Design diagram, generated from [topology.dot](topology.dot).*

### NET_E01 — Interface status

![Interface status](evidence/net-e01-interfaces.png)

All eight interfaces are up with the planned addresses. The PAM gateway address is 10.10.40.1/24 and the WireGuard interface is 10.99.0.2.

### EV-015 — PAM routing

![PAM routing](evidence/ev-015-routing.png)

ens39 is 10.10.40.10/24 with the default and ADMIN routes through 10.10.40.1, so all PAM traffic crosses pfSense.

### NET_E02 — LAN policy

![LAN policy](evidence/net-e02-lan-policy.png)

LAN subnets are blocked from PAM_SERVER on every port. The former allow-any rules are disabled, leaving only the web, DNS and NTP rules shown above the block.

### NET_E03 — PAM egress policy

![PAM egress policy](evidence/net-e03-pam-egress.png)

PAM_SERVER may open RDP/SSH to the Windows asset, SSH to the Linux asset and port 1514 to the SIEM. The remaining rules cover DNS, NTP and software updates.

## Scope

- Until early December both assets were in the LAN zone (Linux 10.10.10.20, Windows 10.10.10.30). Captures from November in other modules show those addresses; the accounts and policies stayed the same after the move.
