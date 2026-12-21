# Engineering Troubleshooting Log

1. **ML CPU Saturation (222% CPU):** Capped `immich-machine-learning` via `docker-compose.override.yml` (`1.5` cores, `1200M` RAM) without touching media/DB volumes.
2. **Ubuntu 24.04 `auditd` Dependency Conflict:** Enabled `noble-updates` in `/etc/apt/sources.list.d/ubuntu.sources` to resolve `libaudit1` version mismatch.
3. **CrowdSec `no datasource enabled` Crash:** Enabled `rsyslog` and configured `/etc/crowdsec/acquis.d/linux-auth.yaml` for `/var/log/auth.log` and `/var/log/syslog`.
4. **UFW Blocking Jellyfin Telemetry:** Added scoped rule allowing Docker bridge (`172.16.0.0/12`) to poll host port `8096`.
5. **Least Privilege Dashboard Healthchecks:** Replaced privileged `/var/run/docker.sock` checks with HTTP `siteMonitor` probes.
