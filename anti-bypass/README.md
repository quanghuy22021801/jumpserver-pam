# Anti-bypass | One path to the assets

PAM controls are only useful if nobody can go around them. Two independent layers enforce the JumpServer path: pfSense filters traffic between zones, and the firewall on each asset accepts SSH/RDP only from the PAM server.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Direct SSH/RDP from the admin workstation succeeded before hardening and fails after it.
- A Kali host in the SEC_TEST zone cannot reach the PAM server or either asset.
- The Windows and Linux assets cannot reach the PAM server.
- An SSH session opened through JumpServer still works and shows the PAM server as its source.

## Access matrix

| Source | PAM 443/22 | Linux 22 | Windows 22/3389 | Enforced by |
|---|---|---|---|---|
| Admin PC 192.168.210.1 | Allowed | Denied | Denied | Host firewall for the assets |
| JumpServer 10.10.40.10 | n/a | Allowed | Allowed | pfSense and host firewall |
| Kali 10.10.20.40 | Denied | Denied | Denied | pfSense |
| Windows asset 10.10.50.30 | Denied | n/a | n/a | pfSense |
| Linux asset 10.10.30.20 | Denied | n/a | n/a | pfSense |

The rules and rollback commands are in the [firewall policy](../config/firewall-policy.md).

## Evidence and analysis

### P09_E01 — Direct access before hardening

![Direct access before hardening](evidence/p09-e01-direct-before.png)

From the admin workstation, TCP/22 to Linux and TCP/3389 to Windows both return TcpTestSucceeded True. An administrator could skip PAM entirely at this point.

### P09_E02 — Block rule on USER

![Block rule on USER](evidence/p09-e02-user-block.png)

USER subnets are blocked from PAM_SERVER on every port. The 104 B counter shows that the rule has already matched traffic.

### P09_E03 — Block rule on APP_SERVER

![Block rule on APP_SERVER](evidence/p09-e03-app-server-block.png)

The same block applies to the server zone, so the Linux asset cannot open connections to the PAM server.

### P09_E04 — Windows asset to PAM

![Windows asset to PAM](evidence/p09-e04-windows-to-pam.png)

From 10.10.50.30, ports 443 and 22 on the PAM server both return False. The column headers Cong and KetNoi mean port and connected.

### P09_E05 — Linux asset to PAM

![Linux asset to PAM](evidence/p09-e05-linux-to-pam.png)

From 10.10.30.20, netcat times out on ports 443 and 22 of the PAM server.

### P09_E06 — Linux host firewall

![Linux host firewall](evidence/p09-e06-ufw.png)

ufw allows TCP/22 from 10.10.40.10 and then denies it for everyone else. The 8083 rule is unrelated to remote administration and was left as it is.

### P09_E07 — Windows host firewall

![Windows host firewall](evidence/p09-e07-windows-firewall.png)

All six enabled RDP and SSH rules accept only the remote address 10.10.40.10.

### P09_E08 — Admin workstation after hardening

![Admin workstation after hardening](evidence/p09-e08-admin-direct-denied.png)

The connections that succeeded in P09_E01 now return False, together with TCP/22 on Windows. Dich, Cong and KetNoi mean destination, port and connected.

### P09_E09 — Kali test host

![Kali test host](evidence/p09-e09-kali-denied.png)

All five attempts time out: PAM on 443 and 22, Linux on 22, Windows on 22 and 3389.

### P09_E10 — Session through PAM

![Session through PAM](evidence/p09-e10-session-via-pam.png)

SSH_CONNECTION starts with 10.10.40.10, which confirms that the working session comes from the PAM server and not from the workstation.

## Scope

- The restriction covers the management ports 22 and 3389. Other services on the assets are not affected.
- Emergency access is the VMware console, which only the infrastructure administrator can open.
