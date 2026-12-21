# Zero-Trust SOC Telemetry Node & Hardened Private Cloud (ARM64)

A hardened, zero-trust Raspberry Pi 4 (4 GB RAM, Ubuntu 24.04 ARM64) combining host hardening, CrowdSec IPS, `auditd` File Integrity Monitoring, and a lightweight Grafana + Loki SIEM (~232 MiB RAM) alongside self-hosted private cloud services behind Tailscale WireGuard HTTPS—with zero open public ports.

## Architecture

```mermaid
flowchart LR
    Client[Remote Client] -->|WireGuard Zero-Trust| TS[Tailscale Serve HTTPS]
    TS --> HP[Homepage Console :3000]
    TS --> GF[Grafana SIEM :3001]
    TS --> APP[Immich & Jellyfin]

    subgraph Hardened RPi4 Host [Ubuntu 24.04 ARM64 - UFW + SSH + sysctl]
        AUTH[/var/log/auth.log] --> CS[CrowdSec IPS]
        CS -->|Auto-Ban| FW[iptables Bouncer]
        AUTH --> PT[Promtail]
        AUD[auditd FIM] --> PT
        CS --> PT
        PT --> LK[Loki] --> GF
    end
```

## Security Controls & Verified Results

| Layer | Tools / Controls | Outcome |
| :--- | :--- | :--- |
| **Zero-Trust Network** | Tailscale WireGuard + Serve TLS + UFW | Zero open router ports; automated HTTPS for all services |
| **Host Hardening** | SSH hardening, CIS `sysctl`, `auditd` FIM, Lynis | Lynis Hardening Index improved from **58** to **63** |
| **IPS & Detection** | CrowdSec + iptables firewall bouncer | Detected `T1110` SSH brute force; automated 4-hour IP ban |
| **Lightweight SIEM** | Grafana + Loki + Promtail (as code) | Centralised LogQL search in ~232 MiB RAM (7-day retention) |
| **Least Privilege & CI** | HTTP `siteMonitor` (no `docker.sock`), CPU/RAM caps, Trivy CI | Eliminated container-escape vector; resolved 222% ML CPU spike |

## Documentation
- [Incident Report: T1110 SSH Brute-Force Lab](docs/incident-response-t1110.md)
- [Engineering Troubleshooting Log](docs/troubleshooting.md)

## Screenshots
<!--
![SOC Console](screenshots/soc-dashboard.png)
![CrowdSec Detection](screenshots/crowdsec-t1110-detection.png)
![Grafana SIEM](screenshots/grafana-loki-query.png)
-->
