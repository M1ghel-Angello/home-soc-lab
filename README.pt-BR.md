# Home SOC Lab

Laboratório em casa para prática de SOC / Blue Team: triagem de alertas, análise de logs e resposta a incidentes.
Feito só com ferramentas gratuitas. Todos os ataques são simulados contra as minhas próprias VMs, numa rede isolada host-only.

[Read in English](README.md)

## Status

- [x] VMware Workstation Pro 17
- [x] VM Kali Linux (2 GB de RAM)
- [x] VM Ubuntu 24.04.5.1 LTS criada (6 GB de RAM, 2 vCPUs, 50 GB de disco) — Wazuh Manager
- [x] VM Windows 11 criada (4 GB de RAM, 2 vCPUs, 60 GB de disco) — estação monitorada
- [ ] Wazuh Manager instalado e painel acessível
- [ ] Agente Wazuh + Sysmon no Windows
- [ ] Linha de base (1 a 2 dias de uso normal)
- [ ] Primeira detecção documentada

## Arquitetura

[VM Windows 11] --logs--> [Wazuh Manager (VM Ubuntu 24.04.5.1)]
[VM Kali Linux] --ataques controlados--> [VM Windows]

Todas as VMs estão na rede host-only do VMware (VMnet1). Nenhuma credencial real é usada no lab.

## Ferramentas

- VMware Workstation Pro 17 — virtualização
- Wazuh — SIEM (manager no Ubuntu 24.04.5.1 LTS)
- Sysmon (configuração SwiftOnSecurity) — logs detalhados do Windows
- Kali Linux — simulação controlada de ataques
- Wireshark — análise de tráfego

## Detecções

| # | Detecção | Eventos / regra | Status |
|---|----------|-----------------|--------|
| 1 | Força bruta em RDP/SSH | Windows 4625 (falha de logon) seguido de 4624 (sucesso) | A fazer |
| 2 | Download suspeito via PowerShell | Sysmon 1 (criação de processo) + Sysmon 3 (conexão de rede) do powershell.exe | A fazer |
| 3 | Phishing simulado | Análise de cabeçalho, remetente, URL e reputação do domínio | A fazer |

Cada detecção é documentada em `detections/` usando o modelo em `detections/template.md`.

## Regras de segurança

- Nunca atacar sistemas que não são meus.
- As VMs ficam numa rede isolada host-only.
- Nenhuma credencial real no lab.
