# Backup and recovery | JumpServer database

The JumpServer database holds users, policies, encrypted account secrets and audit records. Losing it means losing the PAM service, so it is backed up with the installer tool and checked right after the backup.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- The database backup completes and produces a compressed dump.
- The archive passes the gzip test and its table of contents is readable.
- A SHA-256 fingerprint is recorded for later comparison.

## Backup

```bash
cd /opt/jumpserver-installer-v5.2.1
sudo ./jmsctl.sh backup_db

F=$(ls -t /data/jumpserver/db_backup/*.dump.gz | head -1)
gzip -t "$F" && echo "GZIP OK"
gunzip -c "$F" | docker exec -i jms_postgresql pg_restore -l | head -15
sha256sum "$F"
```

## Evidence and analysis

### P10_E01 — Create the backup

![Create the backup](evidence/p10-e01-backup.png)

The installer reports success and writes the dump to /data/jumpserver/db_backup.

### P10_E02 — Verify the backup

![Verify the backup](evidence/p10-e02-verify.png)

The 1.1 MB file passes the gzip test. The archive header names the jumpserver database with 1684 TOC entries, and the SHA-256 value is recorded.

## Restore runbook

1. Store the dump outside the PAM host. Keep the JumpServer `config.txt` separately and encrypted: without its `SECRET_KEY`, the account secrets in the dump cannot be decrypted.
2. Prepare an isolated host with the same JumpServer version.
3. Compare the SHA-256 of the copy with the recorded value, and stop if they differ.
4. Put the saved `config.txt` in place and restore with `sudo ./jmsctl.sh restore_db <dump file>`.
5. Start the service and check sign-in with MFA, the asset and account lists, authorizations, one SSH session and one RDP session.
6. Record the time taken as the measured recovery time.

## Scope

- The backup and its verification were run on December 22, 2026. The restore runbook has not been exercised yet.
- Database dumps are never committed to this repository.
