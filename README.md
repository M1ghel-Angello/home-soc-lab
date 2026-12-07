# Home SOC Lab

Home lab for SOC / Blue Team practice: alert triage, log analysis and incident response.
Built with free tools only. All attacks are simulated against my own VMs, on an isolated host-only network.

[Leia em português](README.pt-BR.md)

## Status

- [x] VMware Workstation Pro 17
- [x] Kali Linux VM (2 GB RAM)
- [x] Ubuntu 24.04.5.1 LTS VM created (6 GB RAM, 2 vCPUs, 50 GB disk) — Wazuh Manager
- [x] Windows 11 VM created (4 GB RAM, 2 vCPUs, 60 GB disk) — monitored workstation
- [ ] Wazuh Manager installed and dashboard accessible
- [ ] Wazuh agent + Sysmon on Windows
- [ ] Baseline (1-2 days of normal use)
- [ ] First detection documented

## Architecture

[Windows 11 VM] --logs--> [Wazuh Manager (Ubuntu 24.04.5.1 VM)]
[Kali Linux VM] --controlled attacks--> [Windows VM]

All VMs are on the VMware host-only network (VMnet1). No real credentials are used in the lab.

## Tools

- VMware Workstation Pro 17 — virtualization
- Wazuh — SIEM (manager on Ubuntu 24.04.5.1 LTS)
- Sysmon (SwiftOnSecurity config) — detailed Windows logs
- Kali Linux — controlled attack simulation
- Wireshark — traffic analysis

## Detections

| # | Detection | Events / rule | Status |
|---|-----------|---------------|--------|
| 1 | RDP/SSH brute force | Windows 4625 (logon failure) followed by 4624 (success) | To do |
| 2 | Suspicious PowerShell download | Sysmon 1 (process creation) + Sysmon 3 (network connection) from powershell.exe | To do |
| 3 | Simulated phishing | Header, sender, URL and domain reputation analysis | To do |

Each detection is documented in `detections/` using the template in `detections/template.md`.

## Safety rules

- Never attack systems that are not mine.
- VMs stay on an isolated host-only network.
- No real credentials in the lab.
