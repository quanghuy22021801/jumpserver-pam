# Account lifecycle | Discovery to revocation

CHG-006 onboards a new non-privileged Linux maintenance account. Separately, the earlier user offboarding test revokes the PAM user rather than the endpoint account.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Discovery, onboarding, credential verification and SSH use observed.
- After revocation, the lifecycle account is absent from Workbench; OS account is locked and expired.
- Earlier user offboarding produced a disabled-login rejection and audited termination action.


## Evidence and analysis

### P06C_E01 — Create local account

![Create local account](evidence/p06c-e01-local-account.png)

id shows pam_lifecycle_test UID/GID 1004 and users group; the passwd status output is partly clipped, so the image chiefly proves account identity.

### P06C_E02 — Run discovery

![Run discovery](evidence/p06c-e02-discovery-task.png)

DISC_LINUX_ACCOUNTS task completes with Success 1, Failed 0, Total 1, approximately 2.9 seconds; the count refers to assets, not new accounts.

### P06C_E03 — Discovery result

![Discovery result](evidence/p06c-e03-discovered-account.png)

The discovered list contains pam_lifecycle_test on Linux-APP-01.

### P06C_E04A — Onboard managed account

![Onboard managed account](evidence/p06c-e04a-managed-account.png)

Linux-Lifecycle-Test / pam_lifecycle_test appears alongside the two existing managed accounts.

### P06C_E04 — Verify credential

![Verify credential](evidence/p06c-e04-credential-test.png)

The task reports Credential verification passed, Success 1 / Failed 0 / Total 1; execution account is non-privileged.

### P06C_DEBUG01 — Authorization defect

![Authorization defect](evidence/p06c-debug01-expiry-error.png)

AUTH_LINUX_LIFECYCLE_TEMP displays Start Date 2026-11-29 and Expiration Date 2096-11-29. This is a configuration defect, not a valid one-hour JIT test.

### P06C_E06 — Use correct account

![Use correct account](evidence/p06c-e06-maintenance-session.png)

whoami and id show pam_lifecycle_test, UID/GID 1004, and hostname ubuntu-endpoint.

### P06C_E07 — Revoke Workbench access

![Revoke Workbench access](evidence/p06c-e07-revoke-account.png)

Only Linux-Operations-SSH remains in the account selector; the lifecycle account is no longer offered.

### P06C_E08 — Lock and expire OS account

![Lock and expire OS account](evidence/p06c-e08-os-offboard.png)

passwd -S changes from P to L and chage shows Account expires Jan 02, 1970; this is OS offboarding evidence.

### EV-074 — Earlier PAM user offboarding

![Earlier PAM user offboarding](evidence/ev-074-user-revocation.png)

In the earlier Nov 28 user test, Workbench shows No Data / Total 0 after group revocation.

### EV-075 — Disable PAM user

![Disable PAM user](evidence/ev-075-user-disabled.png)

The ops.linux user Active toggle is off.

### EV-077 — Deny disabled user

![Deny disabled user](evidence/ev-077-disabled-login.png)

Login page shows This account has been disabled for ops.linux.

### EV-078 — Audit administrative changes

![Audit administrative changes](evidence/ev-078-operate-audit.png)

Operate Logs record pam.admin Terminate Session and Active Yes to No changes.

### EV-079 — Audit denied logins

![Audit denied logins](evidence/ev-079-login-failure.png)

Two Failed login events record This account has been disabled.

## Limitations

- CHG-006 expiry correction is not captured; one-hour expiry is PARTIAL.
- OS lock/expiry does not prove the PAM managed Account Active flag is disabled or all existing sessions ended.
- Earlier user offboarding is a separate run; no final empty Online sessions/devices screenshot. Discovery schedule cleanup unverified.
