# Control validation matrix

PASS denotes the specific captured outcome, not coverage of every path. PARTIAL denotes a gap in scope or evidence. REPORTED and NOT TESTED are not counted as validated controls.

| Control | Observed result | Status | Evidence |
|---|---|---|---|
| Network segmentation | Five interfaces; routed PAM, scoped rules | PASS (configured and sampled) | [Architecture](../architecture/README.md) |
| HTTPS | CA-verified 200; port 80 False, 443 True | PASS (ADMIN) | [Deployment](../deployment/README.md) |
| Identity and MFA | Five users, four groups, OTP challenge | PARTIAL (per-user success missing) | [Deployment](../deployment/README.md) |
| Linux least privilege | Restricted sudo vs admin uid=0; 2/2 credentials | PASS | [Managed assets](../managed-assets/README.md) |
| Windows least privilege | Ops not admin, admin enabled; 2/2 credentials | PASS | [Managed assets](../managed-assets/README.md) |
| Discovery | Five Linux / ten Windows entries, task recovery | PASS (snapshot) | [Managed assets](../managed-assets/README.md) |
| Scoped Authorization | One assigned asset per operator | PASS | [Authorization](../authorization/README.md) |
| JIT Windows | Privileged session; expired connection denied | PASS (new connection) | [Authorization](../authorization/README.md) |
| JIT Linux | Privileged session; expiry ends captured session | PASS | [Authorization](../authorization/README.md) |
| Command Filter | Normal commands accepted, tested command rejected | PASS | [Session controls](../session-controls/README.md) |
| Session audit and replay | Command audit, live SSH, SSH/RDP replay | PASS | [Session controls](../session-controls/README.md) |
| File operations | Upload 279 B; Download 0 B / Delete denied | PASS | [File transfer](../file-transfer/README.md) |
| File audit | Upload record present, denied operations not audited in supplied CAP | PASS (upload only) | [File transfer](../file-transfer/README.md) |
| Login ACL | Reject .30, successful login from ADMIN range | PASS (observed behavior) | [Login ACL](../login-acl/README.md) |
| Login policy closure | Corrected policy and firewall rollback not captured | PARTIAL | [Login ACL](../login-acl/README.md) |
| Account discovery/onboard/verify/use | New account and successful connection | PASS | [Account lifecycle](../account-lifecycle/README.md) |
| Lifecycle authorization expiry | 2096 instead of 2026 | PARTIAL | [Account lifecycle](../account-lifecycle/README.md) |
| Account revocation and OS offboard | Removed from Workbench; OS locked/expired | PASS (scope) | [Account lifecycle](../account-lifecycle/README.md) |
| PAM account disable / session post-check | No final CAP | PARTIAL | [Account lifecycle](../account-lifecycle/README.md) |
| User offboarding | Active off, denied login, termination log | PASS (scope) | [Account lifecycle](../account-lifecycle/README.md) |
| Direct SSH/RDP anti-bypass | Not tested | NOT TESTED | [Future controls](future-controls.md) |
| Secret rotation / backup & restore | Design only | NOT TESTED | [Future controls](future-controls.md) |
| Wazuh ingestion / full E2E | Not implemented or independently rerun | NOT TESTED | [Future controls](future-controls.md) |
