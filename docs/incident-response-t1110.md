# Incident Report: SSH Brute-Force Simulation (MITRE ATT&CK T1110)

- **Technique:** `T1110` (Brute Force) | **Test IP:** `203.0.113.50` (RFC 5737)
- **Trigger:** 8 rapid failed SSH logins for invalid user `admin` logged to `/var/log/auth.log`.
- **SIEM Detection:** Ingested via Promtail into Loki; queried in Grafana using `{job="auth_logs"} |= "203.0.113.50"`.
- **IPS Containment:** CrowdSec triggered `crowdsecurity/ssh-bf` after 6 events and enforced a 4-hour iptables ban via `crowdsec-firewall-bouncer-iptables`.
- **FIM Verification:** `auditd` confirmed active syscall logging on `/etc/ssh/sshd_config.d` (`key=sshd_config`).
