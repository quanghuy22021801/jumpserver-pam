# JumpServer PAM | Privileged Access Management

An isolated lab implementing centralized privileged access with **JumpServer CE 5.2.1**, Ubuntu, Windows and pfSense. Every SSH and RDP session to a managed asset passes through the PAM gateway, where it is authenticated with MFA, authorized, recorded and forwarded to a SIEM. Direct access that skips the gateway is blocked on the network and again on each host.

Built and tested November 24 – December 22, 2026.

![PAM lab topology](architecture/topology.png)

## Key results

- **One access path.** Direct SSH/RDP to the assets fails from the admin workstation and from a Kali test host, while the same assets stay reachable through JumpServer. The PAM server itself accepts connections only from the ADMIN zone.
- **Strong identity.** MFA is enabled for all five users, a wrong OTP is rejected and logged, and `ops.linux` can sign in only from the trusted address.
- **Least privilege.** Two assets and four baseline accounts separate operator from administrator rights; administrative access is granted for a limited time window.
- **Session control.** Restricted Linux commands are rejected, SFTP is upload-only, and SSH/RDP sessions can be monitored live and replayed.
- **Detection.** JumpServer audit events reach Wazuh and raise alerts for failed logins, repeated failures, blocked commands, authorization changes and PAM sessions.
- **Recoverability.** The JumpServer database is backed up, integrity-checked and fingerprinted with SHA-256.

## Repository layout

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
