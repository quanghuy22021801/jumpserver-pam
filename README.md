# JumpServer PAM | Privileged Access Management

An enterprise-style, isolated lab implementing centralized privileged access using **JumpServer CE 5.2.1**, Ubuntu, Windows and pfSense. The project separates identity, asset authorization, operating-system privileges and audit evidence. Documented runs: November 24–29, 2026.

![PAM lab topology](architecture/topology.png)

## Key results

- Managed two assets and four baseline accounts; Linux and Windows credential tests each passed 2/2.
- Validated scoped operator access and manual time-bound Linux/Windows administrative grants; captured expiry behavior.
- Rejected a restricted Linux command while allowing normal commands; demonstrated command audit, live monitoring and SSH/RDP replay.
- Uploaded a 279-byte file through SFTP; Download (0 B) and Delete were denied.
- Observed source-based login rejection and login audit; discovered, onboarded, verified, used and revoked a Linux maintenance account.

## Explore the project

| Module | Reviewer focus |
|---|---|
| [Architecture](architecture/README.md) | pfSense zones, routes and policy scope |
| [Deployment](deployment/README.md) | HTTPS, certificate troubleshooting, identities and OTP challenge |
| [Managed assets](managed-assets/README.md) | SSH/RDP, least privilege and discovery |
| [Authorization](authorization/README.md) | Operator scope and JIT expiry |
| [Session controls](session-controls/README.md) | Command filtering, monitoring, audit and replay |
| [File transfer](file-transfer/README.md) | Upload-only SFTP and audit |
| [Login ACL](login-acl/README.md) | Wildcard defect, transport isolation and login outcomes |
| [Account lifecycle](account-lifecycle/README.md) | Discovery to OS offboarding; user revocation |

Each module includes annotated screenshots and a concise PDF. See the [control validation matrix](validation/README.md) for observed results and gaps, and the [evidence index](evidence/evidence-index.csv) for traceability.

## Scope

Lab-only results; no production readiness claim. Anti-bypass, automated secret rotation, backup/restore, advanced hardening and PAM-to-Wazuh ingestion are not validated. The lifecycle one-hour expiry and firewall rollback are incomplete. Independent end-to-end acceptance of all controls was not rerun.
