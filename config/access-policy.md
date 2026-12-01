# Access policy (report-derived)

| Identity / group | Asset account | Protocol / actions |
|---|---|---|
| GRP_LINUX_OPS | Linux-APP-01 / pam_linux_ops | SSH/SFTP; Connect, Upload |
| GRP_WINDOWS_OPS | Windows-ENDPOINT-01 / pam_win_ops | RDP; Connect |
| ops.linux (manual JIT) | Linux-APP-01 / pam_linux_admin | SSH; Connect within observed window |
| ops.windows (manual JIT) | Windows-ENDPOINT-01 / pam_win_admin | RDP; Connect within observed window |
| sec.auditor | Session and audit review | Separate audit identity |

The tested command policy is ACL_LINUX_OPERATIONS_RESTRICT, Priority 10, Reject, scoped to ops.linux, Linux-APP-01 and pam_linux_ops. See [evidence](../session-controls/README.md).

Intended Login ACL: LOGIN_LINUX_TRUSTED Accept 192.168.210.1 Priority 10, then LOGIN_LINUX_DENY_OTHER Reject * Priority 20. The corrected final configuration was not captured; see [behavioral validation](../login-acl/README.md).
