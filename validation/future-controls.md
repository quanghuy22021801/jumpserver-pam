# Controls not yet validated

- Anti-bypass: separate management paths, host firewall rules and explicit positive/negative tests across LAN/NAT/OPT1; retain break-glass access. Existing endpoint NAT and same-LAN communication are outside the proven boundary.
- Backup/recovery: protect PostgreSQL, configuration secrets, TLS keys and recordings; restore to an isolated instance before measuring RPO/RTO.
- Automated credential rotation and approval workflows: design only; verify edition entitlement before implementation.
- PAM-to-SOC: obtain real Login Logs, Command Audit and Operate Logs, normalize identity/time/outcome, then validate Wazuh ingest and detections. No decoder or alert is claimed here.
- Full acceptance: rerun one approved sequence from login through revocation; verify remaining sessions, policy expiry and temporary firewall rollback.
