# Configuration reference

| File | Applies to |
|---|---|
| [access-policy.md](access-policy.md) | JumpServer users, authorizations, command filter and Login ACL |
| [command-filter.regex](command-filter.regex) | JumpServer command group patterns |
| [firewall-policy.md](firewall-policy.md) | pfSense, ufw and Windows Firewall |
| [jumpserver/syslog.conf.example](jumpserver/syslog.conf.example) | Syslog lines to add to the JumpServer `config.txt` |
| [rsyslog/30-jumpserver-audit.conf](rsyslog/30-jumpserver-audit.conf) | `/etc/rsyslog.d/` on the PAM host |
| [rsyslog/jumpserver-audit.logrotate](rsyslog/jumpserver-audit.logrotate) | `/etc/logrotate.d/` on the PAM host |
| [wazuh/agent-localfile.xml](wazuh/agent-localfile.xml) | `/var/ossec/etc/ossec.conf` on the PAM host |
| [wazuh/local_decoder.xml](wazuh/local_decoder.xml) | `/var/ossec/etc/decoders/` on the Wazuh Manager |
| [wazuh/local_rules.xml](wazuh/local_rules.xml) | `/var/ossec/etc/rules/` on the Wazuh Manager |

Policy files are readable summaries, not exports. The JumpServer `config.txt` holds `SECRET_KEY` and `BOOTSTRAP_TOKEN` and must never be committed; the same applies to Wazuh agent keys.
