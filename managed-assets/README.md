# Managed assets | Least privilege

Two managed assets use distinct operational and administrative accounts. Verify OS privileges separately from connectivity and credential tests.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Linux and Windows Connection Tests: 2/2 each.
- Linux operator has scoped journalctl sudo; admin can obtain uid=0.
- Windows operator is not an administrator; Windows admin membership verified.
- Windows account discovery recovered after a shell compatibility error.

## Evidence and analysis

### AST_E01 — Managed assets

![Managed assets](evidence/ast-e01-assets.png)

Linux-APP-01 (10.10.30.20) and Windows-ENDPOINT-01 (10.10.50.30) are registered with their final addresses and both report connectivity OK.

### EV-036 — Linux credential validation

![Linux credential validation](evidence/ev-036-linux-credential.png)

The two-account task reports success 2, failed 0; this validates stored credentials, not every action.

### EV-034 — Linux operator SSH

![Linux operator SSH](evidence/ev-034-linux-operator.png)

SSH_CONNECTION originates from 10.10.40.10; sudo lists the exact journalctl permission and unrestricted noninteractive sudo requires a password.

### EV-035 — Linux privileged account

![Linux privileged account](evidence/ev-035-linux-admin.png)

pam_linux_admin has NOPASSWD ALL; the elevated id output returns uid=0.

### EV-048 — Windows account classification

![Windows account classification](evidence/ev-048-windows-groups.png)

Both accounts are enabled; admin is in Administrators, ops is in Remote Desktop Users and Event Log Readers.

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

## Scope

- Captures from November show the earlier LAN addresses of the assets; see [Architecture](../architecture/README.md).
- Discovery results are shown in the [account lifecycle](../account-lifecycle/README.md) module.
- No private keys, passwords or account exports are included.
