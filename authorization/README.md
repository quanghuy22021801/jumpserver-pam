# Authorization | RBAC and time-bound access

Separate standing operations access from manual time-bound administrative grants. User and managed Account are distinct identities.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Scoped Workbench access for Linux and Windows operators.
- Windows and Linux JIT administrative sessions tested; expiry outcomes captured.
- Windows expiry denies access; Linux expiry terminates the observed Koko session.


## Evidence and analysis

### EV-060 — Linux standing authorization

![Linux standing authorization](evidence/ev-060-linux-policy.png)

AUTH_LINUX_OPERATIONS displays Connect and Upload; expiration year 2096 reflects long-lived lab authorization.

### EV-061 — Windows standing authorization

![Windows standing authorization](evidence/ev-061-windows-policy.png)

AUTH_WINDOWS_OPERATIONS displays Connect; this is the long-lived baseline, not a short-term grant.

### EV-062 — Windows operator scope

![Windows operator scope](evidence/ev-062-windows-scope.png)

Workbench lists only Windows-ENDPOINT-01 for the Windows operator.

### EV-063 — Linux operator scope

![Linux operator scope](evidence/ev-063-linux-scope.png)

Workbench lists only Linux-APP-01 for the Linux operator.

### EV-064 — Windows time-bound authorization

![Windows time-bound authorization](evidence/ev-064-windows-jit.png)

JIT_WINDOWS_ADMIN_001 records Nov 28 11:30:09 to 11:50:14, about 20 minutes; the description says 15 minutes but actual fields govern.

### EV-066 — Windows privileged session

![Windows privileged session](evidence/ev-066-windows-jit-session.png)

At 11:34:21, whoami is pam_win_admin, hostname WIN-ENDPOINT, and Administrators is enabled.

### EV-068 — Windows access expiry

![Windows access expiry](evidence/ev-068-windows-jit-expiry.png)

The connection dialog reports Permission to access the asset has expired. It does not show termination of an already-running RDP session.

### EV-067 — Linux time-bound authorization

![Linux time-bound authorization](evidence/ev-067-linux-jit.png)

JIT_LINUX_ADMIN_001 records 11:45:56–12:05:56, a 20-minute window.

### EV-071 — Linux privileged session

![Linux privileged session](evidence/ev-071-linux-jit-session.png)

At 12:05:09, pam_linux_admin runs sudo -n id and receives uid=0 before the recorded expiry.

### EV-072 — Linux session expiry

![Linux session expiry](evidence/ev-072-linux-jit-expiry.png)

The Workbench lists only the operations account; Koko reports that access permission expired and ended the session.

## Limitations

- Manual authorization windows, not an automated ticket/approval workflow.
- The standing policy expiry was not shortened in captured evidence; OS admin membership is not dynamically removed by PAM expiry.
- Windows existing-session auto-termination is not proven.
