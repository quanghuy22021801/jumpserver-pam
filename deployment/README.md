# Deployment | HTTPS and identity

JumpServer all-in-one deployment on Ubuntu uses a lab CA and named user identities. The report records installer version 5.2.1; the evidence focuses on web availability and TLS.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Corrected localhost certificate mismatch; CA-verified HTTP/2 200.
- TCP/80 inaccessible from ADMIN while 443 and maintenance SSH remain reachable.
- Five users and four role-oriented groups; OTP challenge observed.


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

Four groups exist for Linux, Windows, PAM administration and audit; the captured membership count is zero at this stage, not final assignment.

### EV-027 — MFA challenge

![MFA challenge](evidence/ev-027-otp-challenge.png)

The OTP challenge is displayed with an empty verification field. This confirms challenge availability, not successful MFA for every user.

## Limitations

- No full docker health capture is supplied; overall container health is reported rather than independently verified here.
- The lab CA test does not prove trust on all clients. Per-user OTP completion is not evidenced.
