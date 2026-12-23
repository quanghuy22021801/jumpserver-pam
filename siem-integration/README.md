# SIEM integration | JumpServer audit in Wazuh

JumpServer audit events leave the PAM host as soon as they are created, so they stay available even if the host is lost. A custom Wazuh decoder and rule set turns them into alerts.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- JumpServer audit events are collected by rsyslog and shipped by a Wazuh agent over WireGuard.
- The custom decoder extracts the user, source address, asset and command.
- Real actions on JumpServer raised alerts for failed login, repeated failures, blocked command, authorization change and PAM session.

## Log pipeline

```mermaid
flowchart LR
  A[JumpServer containers] -->|syslog UDP 5140| B[rsyslog on the PAM host]
  B --> C["/var/log/jumpserver-audit.log"]
  C --> D[Wazuh agent jumpserver-pam]
  D -->|TCP 1514 over WireGuard| E[Wazuh Manager 10.99.0.1]
  E --> F[Decoder and rules 100100-100105]
  F --> G[Dashboard alerts]
```

rsyslog listens only on the gateway address of the JumpServer Docker network, so the port is not exposed to other zones.

## Detection rules

| Rule | Level | Trigger | Alert observed |
|---|---|---|---|
| 100100 | 5 | Failed JumpServer login | Yes |
| 100101 | 10 | Three failed logins from one address within 120 seconds | Yes |
| 100102 | 8 | Login rejected by a Login ACL | Rule only |
| 100103 | 10 | Command rejected by the Command Filter | Yes |
| 100104 | 8 | Asset authorization changed | Yes |
| 100105 | 3 | SSH or RDP session through PAM | Yes |

Files: [decoder](../config/wazuh/local_decoder.xml), [rules](../config/wazuh/local_rules.xml), [agent source](../config/wazuh/agent-localfile.xml), [rsyslog](../config/rsyslog/30-jumpserver-audit.conf), [JumpServer syslog settings](../config/jumpserver/syslog.conf.example).

## Deploy

1. Copy the rsyslog and logrotate files to the PAM host, check them with `sudo rsyslogd -N1` and restart rsyslog.
2. Add the syslog lines to the JumpServer `config.txt` and restart JumpServer.
3. Append the agent source to `ossec.conf` and restart `wazuh-agent`.
4. Copy the decoder and rules to the manager, check them with `sudo /var/ossec/bin/wazuh-analysisd -t` and restart `wazuh-manager`.
5. Paste a real log line into `sudo /var/ossec/bin/wazuh-logtest` and confirm the expected rule.

## Evidence and analysis

### P08_E01 — rsyslog listener

![rsyslog listener](evidence/p08-e01-rsyslog-listener.png)

rsyslogd listens on UDP 192.168.250.1:5140, the Docker network gateway.

### P08_E02 — Agent log source

![Agent log source](evidence/p08-e02-agent-localfile.png)

The agent reads /var/log/jumpserver-audit.log next to its default sources.

### P08_E03 — Agent connection

![Agent connection](evidence/p08-e03-agent-connected.png)

The agent reports a connection to the manager at 10.99.0.1:1514/tcp, which is the WireGuard address.

### P08_E04 — Failed login in wazuh-logtest

![Failed login in wazuh-logtest](evidence/p08-e04-logtest-login.png)

A real failed login is decoded into dstuser ops.linux and srcip 192.168.210.1 and matches rule 100100.

### P08_E05 — Blocked command in wazuh-logtest

![Blocked command in wazuh-logtest](evidence/p08-e05-logtest-command.png)

The rejected passwd command matches rule 100103 with the command, asset and user in the description. The extra spaces come from pasting a wrapped line.

### P08_E06 — Alerts on the dashboard

![Alerts on the dashboard](evidence/p08-e06-dashboard-alerts.png)

Rules 100100, 100103, 100104 and 100105 fire for actions performed on JumpServer. The 5501 alert from ubuntu-endpoint describes the same SSH session from the target host; a 5501 without a matching 100105 would point to a session outside PAM. The empty space between columns was removed to keep the image readable.

### P08_E07 — Repeated failed logins

![Repeated failed logins](evidence/p08-e07-correlation.png)

The correlated alert (rule 100101) keeps the earlier failures in previous_output, with the same source address and target account. The rule ID is below the visible area of the capture.

## Scope

- Alerts are reviewed by an analyst; there is no automatic response.
- Rule descriptions are written in unaccented Vietnamese, as deployed.
