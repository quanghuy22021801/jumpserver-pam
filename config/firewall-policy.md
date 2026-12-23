# Firewall policy

pfSense evaluates the rules of each interface from top to bottom and stops at the first match. Block rules for the PAM server are therefore placed on the interface of the source zone, above any allow rule.

## pfSense

| Source → destination | Port | Action | Purpose |
|---|---|---|---|
| ADMIN_PC → PAM_SERVER | TCP 443, 22 | Allow | PAM web access and host maintenance |
| LAN, USER, APP_SERVER, SEC_TEST → PAM_SERVER | Any | Block | Only ADMIN may reach PAM |
| PAM_SERVER → LINUX_ASSETS | TCP 22 | Allow | SSH and SFTP sessions |
| PAM_SERVER → WINDOWS_ASSETS | TCP 3389, 22 | Allow | RDP sessions and automation |
| PAM_SERVER → SIEM_SERVER | TCP/UDP 1514 | Allow | Wazuh agent traffic |
| PAM_SERVER → PAM_MGMT address | TCP/UDP 53 | Allow | DNS |
| PAM_SERVER → any | UDP 123 | Allow | NTP, required for TOTP |
| PAM_SERVER → Internet | TCP 80, 443 | Allow | Software updates |
| ADMIN_PC → LINUX_ASSETS | TCP 22 | Allow | Maintenance rule; the host firewall on the asset still rejects the connection |

## Linux asset (ufw)

```bash
sudo ufw default allow incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.10.40.10 to any port 22 proto tcp comment 'PAM only'
sudo ufw deny 22/tcp comment 'Block direct SSH'
sudo ufw enable
sudo ufw status numbered
```

The default stays `allow incoming` because only the management port is in scope. The allow rule for PAM must stay above the deny rule.

Rollback: `sudo ufw delete deny 22/tcp`.

## Windows asset (Windows Firewall)

```powershell
# Restrict every enabled allow rule for RDP and SSH to the PAM server
Get-NetFirewallPortFilter | Where-Object { $_.LocalPort -in '3389','22' } |
  Get-NetFirewallRule | Where-Object { $_.Enabled -eq 'True' -and $_.Action -eq 'Allow' } |
  Set-NetFirewallRule -RemoteAddress 10.10.40.10

# Check the result
Get-NetFirewallPortFilter | Where-Object { $_.LocalPort -in '3389','22' } |
  Get-NetFirewallRule | Where-Object Enabled -eq 'True' |
  ForEach-Object { [pscustomobject]@{ Rule = $_.DisplayName; Action = $_.Action; Remote = ($_ | Get-NetFirewallAddressFilter).RemoteAddress } }
```

Rollback: run `Set-NetFirewallRule` on the same rules with `-RemoteAddress Any`.

Keep console access to both machines (VMware) open while changing these rules.
