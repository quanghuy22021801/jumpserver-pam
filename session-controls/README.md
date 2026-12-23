# Session controls | Command filtering and audit

Restrict selected operations and give a distinct Auditor visibility into interactive sessions. Audit evidence links user, asset and account.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Scoped Regex Command Filter rejects the tested cat /etc/passwd command.
- Live monitoring and Accept/Reject command records observed.
- SSH and RDP recordings replayed after session completion.

## Evidence and analysis

### EV-081 — Command Group

![Command Group](evidence/ev-081-command-group.png)

CMD_LINUX_RESTRICTED uses Regular expression and Ignore case with two patterns.

### EV-080 — Command Filter

![Command Filter](evidence/ev-080-command-acl.png)

ACL_LINUX_OPERATIONS_RESTRICT uses Priority 10 and Reject, scoped to the specified Linux operator, asset and account.

### EV-082 — Positive and negative command test

![Positive and negative command test](evidence/ev-082-command-test.png)

whoami, hostname and date return normal output; cat /etc/passwd is explicitly forbidden by the gateway.

### EV-083 — Live session monitoring

![Live session monitoring](evidence/ev-083-monitoring.png)

The Monitoring window shows ops.linux, Linux-APP-01 and its operations account with interactive command output.

### EV-084 — Command audit

![Command audit](evidence/ev-084-command-audit.png)

Accept rows include normal commands; two cat /etc/passwd rows show Reject for the Linux operator.

### P05_E05 — SSH session playback

![SSH session playback](evidence/p05-e05-ssh-replay.png)

Historical Replay shows a recorded terminal session including normal commands and the red forbidden-command output; the player timeline is visible.

### P05_E09 — RDP session playback

![RDP session playback](evidence/p05-e09-rdp-replay.png)

The recording player shows a graphical Windows desktop with elevated PowerShell, account identity and group output; replay is distinct from live monitoring.

## Scope

- Command filtering applies to sessions opened through JumpServer. The [anti-bypass](../anti-bypass/README.md) controls make that the only path.
- Rejected commands also raise an alert in the [SIEM](../siem-integration/README.md).
