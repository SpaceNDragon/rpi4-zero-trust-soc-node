# Zero-Trust SOC Telemetry Node & Hardened Private Cloud (ARM64)

[![Trivy IaC Scan](https://github.com/SpaceNDragon/rpi4-zero-trust-soc-node/actions/workflows/trivy-iac-scan.yml/badge.svg)](https://github.com/SpaceNDragon/rpi4-zero-trust-soc-node/actions/workflows/trivy-iac-scan.yml)

A hardened, zero-trust Raspberry Pi 4 (4 GB RAM, Ubuntu 24.04 ARM64) infrastructure combining **Linux host hardening**, **real-time intrusion prevention (CrowdSec)**, **File Integrity Monitoring (`auditd`)**, and a **lightweight SIEM (Grafana + Loki + Promtail)** alongside self-hosted private cloud services behind Tailscale WireGuard HTTPS—with **zero publicly exposed ports**.

## Architecture

```mermaid
flowchart LR
    Client[Remote Client] -->|WireGuard Zero-Trust Tunnel| TS[Tailscale Serve HTTPS / TLS]
    TS --> HP[Homepage Console :3000]
    TS --> GF[Grafana SIEM :3001]
    TS --> APP[Immich & Jellyfin]

    subgraph Hardened RPi4 Host [Ubuntu 24.04 ARM64 - UFW + SSH + sysctl]
        AUTH[/var/log/auth.log] --> CS[CrowdSec IPS Engine]
        CS -->|Auto-Ban| FW[iptables Firewall Bouncer]
        AUTH --> PT[Promtail Log Shipper]
        AUD[auditd FIM Rules] --> PT
        CS --> PT
        PT --> LK[Loki Log Store] --> GF
    end
```

## Security Controls & Verified Outcomes

| Layer | Tools & Controls | Verified Result |
| :--- | :--- | :--- |
| **Zero-Trust Network** | Tailscale WireGuard + Tailscale Serve TLS + UFW (Default Deny) | Zero open router ports; automated HTTPS across all web UIs; scoped LAN/Docker firewall rules |
| **Host Hardening** | SSH hardening, CIS `sysctl` kernel params, `auditd` FIM, Lynis | Lynis Hardening Index increased from **58** (`124/212`) to **63** |
| **Intrusion Prevention** | CrowdSec + `crowdsec-firewall-bouncer-iptables` | Real-time SSH/Linux threat parsing with automated 4-hour IP bans |
| **Lightweight SIEM** | Grafana + Loki + Promtail (provisioned as code) | Centralised LogQL search over `auth.log`, `auditd`, and CrowdSec logs in **~232 MiB RAM** (7-day retention) |
| **Least Privilege & Resilience** | HTTP `siteMonitor` (no `docker.sock` mount), Docker CPU/RAM caps, `pg_dumpall` backup | Eliminated dashboard container-escape vector; resolved 222% ML CPU saturation while protecting 16,400+ media assets |
| **DevSecOps CI** | GitHub Actions + Trivy IaC Scanner | Automated misconfiguration scanning on every push to `main` |

## Purple-Team Validation (`MITRE ATT&CK T1110`)
- **Scenario:** Simulated rapid SSH brute-force attempts against invalid user `admin` from RFC 5737 test IP `203.0.113.50`.
- **SIEM Query (LogQL):** `{job="auth_logs"} |= "203.0.113.50"`
- **Automated Containment:** CrowdSec triggered `crowdsecurity/ssh-bf` after 6 events and enforced a 4-hour iptables drop rule.
- **Full Write-up:** [`docs/incident-response-t1110.md`](docs/incident-response-t1110.md)

## Engineering Documentation
- [Incident Report: T1110 SSH Brute-Force Simulation](docs/incident-response-t1110.md)
- [Engineering Troubleshooting Log](docs/troubleshooting.md)

## Screenshots

### SOC Telemetry Console (Zero-Trust HTTPS)
![SOC Console](screenshots/soc-dashboard.png)

### MITRE ATT&CK T1110 Detection, Firewall Ban & `auditd` FIM Evidence
![CrowdSec Detection](screenshots/crowdsec-t1110-detection.png)
