# Access policy

| Identity / group | Asset account | Protocol / actions |
|---|---|---|
| GRP_LINUX_OPS | Linux-APP-01 / pam_linux_ops | SSH/SFTP; Connect, Upload |
| GRP_WINDOWS_OPS | Windows-ENDPOINT-01 / pam_win_ops | RDP; Connect |
| ops.linux (manual JIT) | Linux-APP-01 / pam_linux_admin | SSH; Connect within observed window |
| ops.windows (manual JIT) | Windows-ENDPOINT-01 / pam_win_admin | RDP; Connect within observed window |
| sec.auditor | Session and audit review | Separate audit identity |

The tested command policy is ACL_LINUX_OPERATIONS_RESTRICT, Priority 10, Reject, scoped to ops.linux, Linux-APP-01 and pam_linux_ops. See [evidence](../session-controls/README.md).

## Login ACL

| Policy | Source | Action | Priority |
|---|---|---|---|
| LOGIN_LINUX_TRUSTED | 192.168.210.1 | Accept | 10 |
| LOGIN_LINUX_DENY_OTHER | * | Reject | 20 |

Both policies apply to ops.linux. See [evidence](../login-acl/README.md).

## MFA

OTP is enabled for all five users: admin, pam.admin, ops.linux, ops.windows and sec.auditor. See [evidence](../deployment/README.md).
