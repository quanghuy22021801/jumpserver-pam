# Control validation matrix

PASS means that the listed result was observed and is backed by a screenshot or log in the linked module. It does not cover paths that were not tested.

| Control | Observed result | Status | Evidence |
|---|---|---|---|
| Network segmentation | Eight interfaces up; only ADMIN reaches the PAM server | PASS | [Architecture](../architecture/README.md) |
| HTTPS | Certificate verified by the lab CA; port 443 open, port 80 closed | PASS | [Deployment](../deployment/README.md) |
| Named identities | Five users in role-oriented groups | PASS | [Deployment](../deployment/README.md) |
| MFA | Enabled for all users; wrong OTP rejected and logged | PASS | [Deployment](../deployment/README.md) |
| Login ACL | Accept 192.168.210.1, reject others; rejection seen at login | PASS | [Login ACL](../login-acl/README.md) |
| Linux least privilege | Operator limited to one sudo command; administrator separate | PASS | [Managed assets](../managed-assets/README.md) |
| Windows least privilege | Operator is not in Administrators | PASS | [Managed assets](../managed-assets/README.md) |
| Account discovery | Discovery tasks succeed; new Linux account found | PASS | [Account lifecycle](../account-lifecycle/README.md) |
| Scoped authorization | Each operator sees one assigned asset | PASS | [Authorization](../authorization/README.md) |
| Time-bound access, Windows | Administrative session; new connection denied after expiry | PASS | [Authorization](../authorization/README.md) |
| Time-bound access, Linux | Administrative session; ended at expiry | PASS | [Authorization](../authorization/README.md) |
| Command filter | Normal commands accepted, restricted command rejected | PASS | [Session controls](../session-controls/README.md) |
| Session audit and replay | Command audit, live monitoring, SSH and RDP replay | PASS | [Session controls](../session-controls/README.md) |
| File transfer | Upload allowed; download and delete denied; upload audited | PASS | [File transfer](../file-transfer/README.md) |
| Account onboarding and use | Credential verified and used for an SSH session | PASS | [Account lifecycle](../account-lifecycle/README.md) |
| Account offboarding | Removed from Workbench; OS account locked and expired | PASS | [Account lifecycle](../account-lifecycle/README.md) |
| User offboarding | User disabled, login denied, changes audited | PASS | [Account lifecycle](../account-lifecycle/README.md) |
| Anti-bypass, network layer | Kali cannot reach PAM or assets; assets cannot reach PAM | PASS | [Anti-bypass](../anti-bypass/README.md) |
| Anti-bypass, host layer | Admin workstation denied on SSH/RDP; session through PAM works | PASS | [Anti-bypass](../anti-bypass/README.md) |
| SIEM alerting | Alerts for rules 100100, 100101, 100103, 100104 and 100105 | PASS | [SIEM integration](../siem-integration/README.md) |
| Database backup | Dump created, archive verified, SHA-256 recorded | PASS | [Backup and recovery](../backup-recovery/README.md) |

Controls that are not implemented are listed in the [roadmap](roadmap.md).
