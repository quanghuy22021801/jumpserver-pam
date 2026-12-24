# Roadmap

These items are not implemented in the lab. They are ordered by the value they would add in a real deployment.

1. **Restore drill.** Run the [restore runbook](../backup-recovery/README.md#restore-runbook) on an isolated host and measure recovery time and data loss.
2. **Automatic credential rotation.** Change the passwords and keys of managed accounts on a schedule and after each administrative session.
3. **Directory integration.** Connect JumpServer to LDAP/AD so that joining and leaving the organization updates PAM access.
4. **Approval workflow.** Replace manually created time windows with a request, approval and automatic expiry.
5. **High availability.** Add a second PAM node with a shared database and recording storage, because PAM is now the only path to the assets.
6. **Login ACL alert.** Trigger rule 100102 with a real rejection and confirm the alert in Wazuh.
7. **Log transport and response.** Use TLS for syslog and add automatic response for high-level alerts.
