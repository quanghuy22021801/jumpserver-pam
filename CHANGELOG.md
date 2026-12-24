# Changelog

## 2026-12-23

### Added
- Anti-bypass module: pfSense blocks and host firewalls restrict SSH/RDP to the PAM server.
- SIEM integration module: rsyslog, Wazuh decoder, rules 100100-100105 and observed alerts.
- Backup and recovery module: database backup, verification and restore runbook.
- MFA evidence for all users and the final Login ACL policies.
- Deployable rsyslog and Wazuh files and a firewall policy under `config/`.
- README with a short visual tour and the problems solved, plus a Vietnamese summary.

### Changed
- Network redesigned from five to eight pfSense interfaces; assets moved to the APP_SERVER and USER zones.
- Topology, validation matrix, evidence index and PDF briefs updated to the final state.
- `validation/future-controls.md` renamed to `validation/roadmap.md`.

### Removed
- Screenshots of the earlier five-interface network, account lists with unrelated local accounts, and a maintenance authorization with a wrong expiry date.

## 2026-11-29

- SSH/RDP replay, SFTP controls, source Login ACL and maintenance account lifecycle.
- Baseline segmentation, TLS, identities, managed accounts, authorization, time-bound access, user offboarding, command filter and session controls (2026-11-28).
