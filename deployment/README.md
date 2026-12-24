# Deployment | HTTPS and identity

JumpServer CE 5.2.1 is installed all-in-one on Ubuntu, served over HTTPS with a certificate from a lab CA, and used through named identities with MFA.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Corrected localhost certificate mismatch; CA-verified HTTP/2 200.
- TCP/80 inaccessible from ADMIN while 443 and maintenance SSH remain reachable.
- Five named users and four role-oriented groups.
- MFA enabled for all five users; a wrong OTP is rejected and logged.

## Evidence and analysis

### EV-017 — Certificate verification

![Certificate verification](evidence/ev-017-certificate.png)

server.crt validates OK against PAM Lab Root CA; CN and IP SAN are 10.10.40.10.

### EV-019 — TLS failure diagnosis

![TLS failure diagnosis](evidence/ev-019-tls-mismatch.png)

curl rejects a certificate named localhost for the target IP; this is a hostname mismatch, not failed network reachability.

### EV-021 — Web recreation and retest

![Web recreation and retest](evidence/ev-021-https-retest.png)

After recreating the web container, curl with the lab CA returns HTTP/2 200 at 10.10.40.10.

### EV-023 — HTTPS reachability

![HTTPS reachability](evidence/ev-023-port-test.png)

Test-NetConnection returns 80 False, 443 True, 22 True from the ADMIN workstation.

### EV-025 — Individual identities

![Individual identities](evidence/ev-025-users.png)

Five users are listed, including admin, pam.admin, ops.linux, ops.windows and sec.auditor.

### EV-026 — Role-oriented groups

![Role-oriented groups](evidence/ev-026-groups.png)

Four groups exist for Linux, Windows, PAM administration and audit; the capture was taken right after creation, before members were assigned.

### EV-027 — MFA challenge

![MFA challenge](evidence/ev-027-otp-challenge.png)

After a correct password, JumpServer asks for a one-time code before it opens the session.

### MFA_E01 — MFA status per user

![MFA status per user](evidence/mfa-e01-users.png)

The MFA column shows Enable for all five users, including the built-in admin account.

### MFA_E02 — OTP outcomes in Login Logs

![OTP outcomes in Login Logs](evidence/mfa-e02-login-audit.png)

Login Logs record successful MFA logins for ops.linux and sec.auditor, and one failed attempt with the reason that the virtual MFA code is incorrect.

## Scope

- Certificates come from a lab CA, so each client must trust that CA.
- Identities are local JumpServer users; there is no LDAP/AD integration.
