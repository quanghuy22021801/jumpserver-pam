# JumpServer PAM | Privileged Access Management

**English** | [Tiếng Việt](README.vi.md)

A hands-on lab that puts every administrator session behind one controlled gateway. Users sign in to **JumpServer CE 5.2.1** with MFA, reach only the servers they are allowed to use, never see the server passwords, and leave a full audit trail that raises alerts in **Wazuh**.

| | |
|---|---|
| **Problem** | Administrators connect straight to servers with shared passwords, permanent admin rights and no record of what they did |
| **Solution** | One PAM gateway with MFA, least privilege, time-limited admin access, session recording and SIEM alerts; direct SSH/RDP to the servers is blocked |
| **Built with** | JumpServer, pfSense, Wazuh, WireGuard, rsyslog, Docker, Ubuntu, Windows, Kali Linux |
| **Period** | November 24 – December 22, 2026 |

![PAM lab topology](architecture/topology.png)

## Two-minute tour

<table>
<tr>
<td width="50%" valign="top"><b>1. Before: anyone with a password could skip PAM</b><br><br><img src="anti-bypass/evidence/p09-e01-direct-before.png" alt="Direct SSH and RDP from the admin workstation succeed"><br>From the admin workstation, direct SSH and RDP both succeed.</td>
<td width="50%" valign="top"><b>2. After: the direct path is closed</b><br><br><img src="anti-bypass/evidence/p09-e08-admin-direct-denied.png" alt="Direct SSH and RDP from the admin workstation fail"><br>The same connections now return False. Access through JumpServer still works. <a href="anti-bypass/README.md">Details</a></td>
</tr>
<tr>
<td valign="top"><b>3. A forbidden command is stopped inside the session</b><br><br><img src="session-controls/evidence/ev-082-command-test.png" alt="cat /etc/passwd is rejected by the gateway"><br>Normal commands run; the restricted one is rejected and audited. <a href="session-controls/README.md">Details</a></td>
<td valign="top"><b>4. Admin rights end on time</b><br><br><img src="authorization/evidence/ev-072-linux-jit-expiry.png" alt="JumpServer closes the session when the permission expires"><br>When the time window ends, JumpServer closes the open session. <a href="authorization/README.md">Details</a></td>
</tr>
</table>

**5. Violations become alerts in Wazuh**

![Wazuh alerts for JumpServer events](siem-integration/evidence/p08-e06-dashboard-alerts.png)

Failed login, blocked commands, authorization change and PAM session, raised by custom rules 100100-100105. Rows 5501 and 5502 are built-in Wazuh rules for logins on the Linux hosts. [Details](siem-integration/README.md)

## Problems solved along the way

| Problem | Cause | Fix |
|---|---|---|
| The Wazuh agent could not read JumpServer audit logs | Audit events are kept in the database, and the containers cannot send syslog to `127.0.0.1` on the host | rsyslog listens only on the Docker gateway address and writes a file for the Wazuh agent ([SIEM](siem-integration/README.md)) |
| Direct access was still possible with PAM in place | A maintenance rule on pfSense still allowed SSH from the admin zone | A second layer on each host accepts SSH/RDP only from the PAM server ([Anti-bypass](anti-bypass/README.md)) |
| The first login policy was too broad | The Accept policy contained a `*` wildcard, so it would match every source | Accept one trusted address, then reject everything else ([Login ACL](login-acl/README.md)) |
| Account discovery failed on Windows | Generated commands used `&&`, which PowerShell 5.1 does not support | Change the default OpenSSH shell to `cmd.exe` and rerun ([Managed assets](managed-assets/README.md)) |
| HTTPS verification failed | The certificate was issued for `localhost`, not for the server address | Issue a certificate for 10.10.40.10 from the lab CA and recreate the web container ([Deployment](deployment/README.md)) |

## What this project demonstrates

- **Identity and access:** MFA, role separation, least privilege, time-limited access, account onboarding and offboarding.
- **Network security:** eight-zone segmentation on pfSense, host firewalls, WireGuard, tests from an attacker's position.
- **Detection:** log pipeline design, custom Wazuh decoder and rules, correlation of repeated failures.
- **Operations:** Docker deployment, TLS with a private CA, verified backups, evidence with SHA-256 hashes.

## Explore the project

| Module | Contents |
|---|---|
| [Architecture](architecture/README.md) | Eight pfSense zones, routes and firewall policy |
| [Deployment](deployment/README.md) | HTTPS with a lab CA, identities and MFA |
| [Managed assets](managed-assets/README.md) | SSH/RDP assets, least privilege and discovery |
| [Authorization](authorization/README.md) | Operator scope and time-bound administrative access |
| [Session controls](session-controls/README.md) | Command filtering, monitoring, audit and replay |
| [File transfer](file-transfer/README.md) | Upload-only SFTP and audit |
| [Login ACL](login-acl/README.md) | Source-based login restriction |
| [Account lifecycle](account-lifecycle/README.md) | Discovery, onboarding, use and offboarding |
| [Anti-bypass](anti-bypass/README.md) | Two-layer enforcement of the PAM path |
| [SIEM integration](siem-integration/README.md) | rsyslog, Wazuh decoder, rules and alerts |
| [Backup and recovery](backup-recovery/README.md) | Database backup, verification and restore runbook |

Supporting material:

- [`config/`](config/README.md): access and firewall policy, command filter patterns, rsyslog and Wazuh files.
- [`validation/`](validation/README.md): control matrix with the observed result for each control, and the [roadmap](validation/roadmap.md).
- [`evidence/`](evidence/README.md): evidence index and SHA-256 manifest.

Each module has annotated screenshots and a PDF version of the same content (`technical-brief.pdf`).

## Scope

This is a lab with two managed assets and one PAM host. A restore drill, high availability, LDAP/AD integration, approval workflow and automatic credential rotation are not implemented; see the [roadmap](validation/roadmap.md). Secrets, agent keys, database dumps and recordings are never stored in this repository.
