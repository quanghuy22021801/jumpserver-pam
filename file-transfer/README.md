# File transfer | Upload-only SFTP

CHG-005 uses the Linux operations account through Web Terminal File Manager. The positive transfer and denied operations are separate from the network access policy.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- 279-byte maintenance checklist uploaded; endpoint ownership verified.
- Download denied with 0 B transferred; Delete denied.
- File Transfer Audit records the successful Upload.


## Evidence and analysis

### P05_E07B — Upload and endpoint verification

![Upload and endpoint verification](evidence/p05-e07b-upload.png)

File Manager lists maintenance-checklist.txt; the terminal ls -l output confirms the file under /tmp and owner pam_linux_ops, 279 B.

### P05_E07C — Upload versus Download

![Upload versus Download](evidence/p05-e07c-download-denied.png)

The transfer queue shows Upload Completed and Download Permission denied with 0 B transferred.

### P05_E07D — Delete negative test

![Delete negative test](evidence/p05-e07d-delete-denied.png)

The Delete confirmation is followed by File operation failed / Permission denied.

### P05_E08 — Transfer audit

![Transfer audit](evidence/p05-e08-upload-audit.png)

Success Yes, User ops.linux, Asset Linux-APP-01, Account pam_linux_ops, Operation Upload and start time 12:34:48 on Nov 29 are visible.

## Limitations

- The source workstation IP is not established by these CAPs.
- Audit confirms Upload; no deny audit record is supplied. No network-wide DLP claim.
