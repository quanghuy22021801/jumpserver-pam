# Login ACL | Source-based access control

The login restriction applies to ops.linux, not asset authorization. A transport timeout is isolated before testing the application-layer reject.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Identified an overly broad Accept wildcard.
- Observed a JumpServer Login ACL rejection after HTTPS became reachable.
- Login Logs show rejected and successful events for ops.linux.


## Evidence and analysis

### P06_DEBUG01 — Initial policy error

![Initial policy error](evidence/p06-debug01-wildcard-error.png)

LOGIN_LINUX_TRUSTED contains * and 192.168.210.1 with Accept, Priority 10; the wildcard can defeat source restriction.

### P06_DEBUG03 — Transport-layer failure

![Transport-layer failure](evidence/p06-debug03-https-timeout.png)

The browser reports connection timeout before the test exception; this is not an application ACL rejection.

### P06_NET01 — Firewall baseline

![Firewall baseline](evidence/p06-net01-lan-block.png)

The LAN block to PAM_SERVER is above default allow, so an ingress LAN exception must precede it.

### P06_E02 — Application rejection

![Application rejection](evidence/p06-e02-acl-reject.png)

JumpServer displays The current login ACL rules forbid login for ops.linux. Browser chrome is masked in the portfolio copy.

### P06_E03 — Positive and negative audit

![Positive and negative audit](evidence/p06-e03-login-audit.png)

Login Logs show Failed from 10.10.10.30 at 15:16:35 and Success for ops.linux at 15:23:11; the successful IP is clipped after 192.168.210.

## Limitations

- Intended final Accept: 192.168.210.1 Priority 10; Reject: * Priority 20. Corrected policy CAP is missing.
- Temporary LAN TCP/443 exception from 10.10.10.30 was reported; its exact final rule and rollback are not captured.
- Login Logs show Password; this does not prove OTP completion or browser certificate trust.
