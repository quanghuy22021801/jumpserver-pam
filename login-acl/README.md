# Login ACL | Source-based access control

ops.linux may sign in to JumpServer only from the trusted admin address. The restriction is checked at login, before any asset authorization applies.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Found and corrected an overly broad Accept rule; the final policy accepts 192.168.210.1 and rejects every other source.
- Observed a JumpServer Login ACL rejection after HTTPS became reachable.
- Login Logs show rejected and successful events for ops.linux.

## Evidence and analysis

### P06_E04 — Accept the trusted source

![Accept the trusted source](evidence/p06-e04-accept-trusted.png)

LOGIN_LINUX_TRUSTED accepts only 192.168.210.1 and is evaluated first, with priority 10.

### P06_E05 — Reject every other source

![Reject every other source](evidence/p06-e05-reject-other.png)

LOGIN_LINUX_DENY_OTHER rejects any address with priority 20, so it applies only when the first policy does not match.

### P06_DEBUG01 — Initial policy error

![Initial policy error](evidence/p06-debug01-wildcard-error.png)

LOGIN_LINUX_TRUSTED contains * and 192.168.210.1 with Accept, Priority 10; the wildcard would have defeated the source restriction. It was removed, which leads to the final policy in P06_E04.

### P06_DEBUG03 — Transport-layer failure

![Transport-layer failure](evidence/p06-debug03-https-timeout.png)

The first test from another source ended in a timeout because pfSense dropped the connection. The application rule was therefore tested separately, with a temporary firewall exception.

### P06_E02 — Application rejection

![Application rejection](evidence/p06-e02-acl-reject.png)

JumpServer displays The current login ACL rules forbid login for ops.linux. Browser chrome is masked in the portfolio copy.

### P06_E03 — Positive and negative audit

![Positive and negative audit](evidence/p06-e03-login-audit.png)

Login Logs show Failed from 10.10.10.30 at 15:16:35 and Success for ops.linux at 15:23:11; the successful IP is clipped after 192.168.210.

## Scope

- pfSense already blocks other zones from the PAM server, so the Login ACL is a second layer if a network rule is ever opened by mistake.
- The rejection test was run from 10.10.10.30, the address of the Windows asset at that time.
