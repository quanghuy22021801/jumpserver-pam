# Managed assets | Least privilege

Two managed assets use distinct operational and administrative accounts. Verify OS privileges separately from connectivity and credential tests.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Linux and Windows Connection Tests: 2/2 each.
- Linux operator has scoped journalctl sudo; admin can obtain uid=0.
- Windows operator is not an administrator; Windows admin membership verified.
- Windows account discovery recovered after a shell compatibility error.


## Evidence and analysis

### EV-036 — Linux credential validation

![Linux credential validation](evidence/ev-036-linux-credential.png)

The two-account task reports success 2, failed 0; this validates stored credentials, not every action.

### EV-034 — Linux operator SSH

![Linux operator SSH](evidence/ev-034-linux-operator.png)

SSH_CONNECTION originates from 10.10.40.10; sudo lists the exact journalctl permission and unrestricted noninteractive sudo requires a password.

### EV-035 — Linux privileged account

![Linux privileged account](evidence/ev-035-linux-admin.png)

pam_linux_admin has NOPASSWD ALL; the elevated id output returns uid=0.

### EV-039 — Linux inventory

![Linux inventory](evidence/ev-039-linux-discovery.png)

The list contains five discovered accounts and three pending; discovered accounts are not automatically managed.

### EV-048 — Windows account classification

![Windows account classification](evidence/ev-048-windows-groups.png)

Both accounts are enabled; admin is in Administrators, ops is in Remote Desktop Users and Event Log Readers.

### EV-050 — Windows network policy

![Windows network policy](evidence/ev-050-windows-firewall.png)

PAM_SERVER is allowed to WINDOWS_ASSETS on TCP/3389 and TCP/22 for RDP and SSH automation.

### EV-052 — Windows credential validation

![Windows credential validation](evidence/ev-052-windows-credential.png)

Connection Tests report two successful accounts and zero failures.

### EV-053 — Windows operator privilege

![Windows operator privilege](evidence/ev-053-windows-operator.png)

whoami returns win-endpoint\pam_win_ops and the administrator-group check is False; this is endpoint privilege evidence.

### EV-055 — Windows administrative RDP

![Windows administrative RDP](evidence/ev-055-windows-admin.png)

The RDP desktop shows elevated PowerShell and enabled Administrators membership; it demonstrates the administrative account context.

### EV-056 — Windows discovery failure

![Windows discovery failure](evidence/ev-056-discovery-error.png)

Ansible fails because the PowerShell shell rejects the && statement separator.

### EV-057 — Windows discovery recovery

![Windows discovery recovery](evidence/ev-057-discovery-retest.png)

The subsequent task succeeds for one asset, zero failures, in 9.07 seconds; the report attributes recovery to setting the OpenSSH default shell to cmd.exe.

### EV-059 — Windows inventory

![Windows inventory](evidence/ev-059-windows-discovery.png)

The discovered account list contains ten entries; it is inventory, not ten vaulted credentials.

## Limitations

- No raw private keys, passwords, or account export is distributed.
- Event Log Readers membership was configured but reading event logs was not separately tested.
- Discovery counts are historical snapshots, not a current unique enterprise inventory.
